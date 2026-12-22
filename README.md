# Vector search

Install this package with `hirsel add github:hirsel-lang/vector`.
Hirsel 0.4.4 or later supplies `std@1` and `store@1`.

`hirsel.ai/vector@1/vector` finds the rows of a `store` table nearest to a query
vector. Vectors are `List[i8]` codes. It has two forms. Form A is an exact
flat scan for small tables, up to about 10,000 rows. Form B is an IVF index
with RaBitQ codes for larger tables. It is read through a projector and
reranks its candidates exactly (Store 3.2). Both forms take a prefilter
bitset that restricts a query to some rows before it scores them
(Store 3.3).

## Form A

### Declaring

Call `vector.declare(mut d, mut t, name, metric, code, ordinal)` between
`store.declare_table` and `store.finish`. `code` is a described function
`fn(K, V) -> Result[List[i8], Capacity]` that returns a row's vector. Every
row of the table has a vector. `ordinal` is a described function
`fn(K) -> u64` that gives a row's bit in a prefilter (see Filtering).

The index is a store covering index named `name` on the table. Its payload
is the row's code. It changes in the same transaction as the row, and a
query sees the transaction's own writes. The store records the index's
revision, so a changed `code` function, row codec or default rebuilds the
index at the next `Migrate`. While the index builds, a query returns
`Store(NotReady(name))`. `vector.entry_index(v)` returns the store's handle
for store operations such as `store.rebuild_index`.

### Querying

Call `vector.query(tx, v, query, k, filter)` with a `store.Tx` from
`store.run` or `store.look`, and `Every` or a prefilter. It returns at most `k` hits, nearest first. Each hit holds the
row's key and its exact integer score. A larger score is nearer:

| Metric | Score |
|---|---|
| `Dot` | `Σ q[i] · c[i]` |
| `L2` | `−Σ (q[i] − c[i])²` |

The score is computed in `i64`, so it never overflows: a code of `n`
elements is at most `n · 65025` in magnitude. `vector.score(metric, query,
code)` is the same function.

Equal scores rank in increasing primary key order, the table's key codec
order. One store state therefore gives one result.

Every allowed row's code must have the query's length. One whose code does
not refuses the query with `Dimensions(query length, code length)`.

### Cost

A query scans the whole index once and scores every code: `O(n · d)` for
`n` rows of `d` elements. It keeps the `k` best hits in order, which costs
`O(n · log k)` comparisons and up to `O(k)` moves per admitted hit. The scan
records one read span over the whole index, so a transaction that queries
conflicts with any concurrent write to the table.

Store lends each current-schema code from the page (`store.next_i8_entry`),
so a query copies no code. A hit is built only when it would
enter the top `k`. The index is opened once, at the first row step. Older
schema rows and malformed rows are decoded as before.

A lent code is scored 16 elements at a time in exact integer arithmetic, and
the elements past the last whole 16 one at a time, so a score never depends on
which path computed it. Over 10,000 rows on x86-64 a query runs 6,200
instructions a row at 128 dimensions and 9,100 at 768 (`hirsel build
--release`). About 5,400 of them are Store's step to the row, whatever its
length.

A snapshot itself is cheap; stepping it a row at a time is not. On one busy
x86-64 core, opening one and reading a row took 9 µs. Reading 10,000 rows
without scoring them took 380–1,170 ns a row with one row to a value, and
13–16 ns with 32 rows to a value, at 128 and at 768 dimensions alike.

Charges against the copying scan of `c1595a59` (its Vector loop over
`store.next_entry`), by hand from MEM-24 and the MEM-30 reference count, one
step per call and back edge (`d` is the code length; `u16_at` is 3 steps,
`entry_at` 10, `read_le` 3). The old Store frame per row is `next_entry`,
`next_bytes`, `next_page_range`, `cursor_next` (40 with `cursor_row`),
`logical_key` (6) and `note_index_step` (8): 58. The new one is
`next_i8_entry`, `step_entry`, `cursor_read` (25), the key closure (8), the
span (3), `entry_parts` and the visit: 43. Calls both paths make (key and
primary decode, `row_value`) are left out. The first row is scored one
element at a time and the query is then laid out once for the rows after it,
so an empty index or `k == 0` pays nothing for it. The refusal value and its
order are unchanged in every class.

| Input | Bytes | Reference steps |
| --- | --- | --- |
| `Foreign`, `Stale`, `NotReady` or malformed index, any `k` | 0 | 0: the same calls run up to the same readiness check, before `list.len(q)` |
| `k == 0` on a ready index | − the range open (bound copies and the outer cursor) | − the range open: no cursor is opened |
| Empty index, `k > 0` | − the outer cursor and its bound copies | − the outer cursor's open and first step |
| Current-schema row, `Every` or `Only` | − key copy, logical key, value copy, span key copy and its growth, `List[i8]` backing (`d` rounded to 8); the span keys are allocated at their exact size | Store frame 58 → 43 calls (45 when the leaf has a key prefix, + 2 on a leaf's first row), − the list decode's `d` element reads, pushes and back edges; + 9 for the lend check, + 1 top-`k` length read; the first row + `d` byte widenings, a later one at most 13 steps for each 16 elements in place of their 16 back edges and widenings |
| The query's layout, once, after the first row | + 1 byte an element for `L2`, 2 for `Dot` | + at most 6 for each element, less than the first two rows save |
| Row outside an `Only` filter | − the same, and no code is touched | − the same, and no code is touched |
| Code of another length | as its row class | as its row class; the same `Dimensions` value at the same row |
| Older schema or malformed row | − the cursor copies | Store frame 58 → 43 calls, + the lend check: 2 for a row under 6 bytes, 6 for an older schema, 9 for a bad count; at worst (bad count, key prefix, a leaf's first row) 58 → 56 |
| Compiler revisions present or absent | 0 | 0: no revision value is read or built |

Building the `Index` handle at declaration takes 5 more reference steps and
no bytes. The step law `exact_charges` runs the copying scan as a reference
on an empty index, `k == 0`, current rows, a short code and a backfilling
index. At the least step limit the reference finishes under, the query must
return the same value. A query that read `list.len(q)` before readiness, or
that probed and reopened the index, or built revision values, fails it.

## Form B

### Declaring

Call `vector.declare_ivf(mut d, source, name, metric, code, ordinal, shape)` after
`store.finish`, with the finished source `Table`. `shape` is
`Shape{dims, clusters, steps}`: every code has `dims` elements, the index
trains `clusters` centroids, and every commit that folds rows is bounded at
`steps`. `dims` of 0, `dims` above 4096 once padded to a power of two (at
least 8), or 0 clusters are refused with `Shape(shape)`. The call declares
a projection `name` (its tables are `name.scan_blocks`, `.refine`,
`.mentions`, `.fill`, `.gens`, `.lineages` and `.rotated`) and registers its projector. The
store's head steps it as `store.tend(mut db, limits)` quanta (STORE-SPEC §11.12a), and a
program without a runner calls `tend` itself until `store.idle(debt)`. A present row writes
one posting toward `limits.postings`, in a fold page and a merge page alike.

The projector folds the source into immutable generations (STORE-SPEC
§1.14). A generation encodes each row once:

- It finds the row's nearest centroid by L2, the lowest index on a tie.
- It rotates the residual with three rounds of fixed random signs and an
  integer Walsh-Hadamard transform, over the code zero-padded to `D`
  elements.
- It keeps the residual's sign bits, packed 32 vectors to a block (one byte
  per vector per 8 dimensions, as the kernel reads them), with the
  estimator's factors.
- It packs the slots' 4-bit extended codes (Extended RaBitQ) and factors
  into refinement sections of its own table, keyed `(generation, cluster,
  block, section)`. A section holds up to `4096 / D` slots (at most 32),
  each as its factor's eight bytes and `D / 2` code bytes, so a query
  reads only the sections that hold a slot the 1-bit pass kept.
  A key's mention keeps its raw code for merges.

The IVF layout is 3: sign planes in `name.scan_blocks`, keyed
`(generation, cluster, block)`, and refinement sections in `name.refine`.
Layouts 1 and 2 kept both in one `name.blocks` table, and a Store that
holds one is refused: under `Open`, `declare_ivf` returns
`Store(Missing("name.scan_blocks"))`; under `Migrate`, `store.seal` returns
`Undeclared("name.blocks")`. Rebuild such an index by declaring the source
and the index in a fresh Store and copying the source rows into it.

A delete is a mask. A merge writes each key's newest mention among its
inputs and encodes the row again under the output's centroids. It writes a
mask only when the merge may not drop masks.

Centroids are trained once, by 8 rounds of k-means on a reservoir of up to
`32 · clusters` rows sampled across the whole source. The projection name
seeds the sampler, so rebuilding the same source under the same name uses
the same sample. Training starts with the first sampled row as a centroid,
then takes the sampled row farthest from its nearest chosen centroid until
it has `clusters` seeds. Training runs at a generation's first write, when
no live generation has trained centroids and the source has at least
`4 · clusters` rows. The training commit's step budget covers the scan
and clustering. Until training, a generation uses one zero centroid.
A newer generation takes the newest trained centroids.

A merge from the oldest generation folds the whole index, and it
re-clusters when the data has drifted from the lineage. At its first page
it takes a stride sample of the inputs' rows: with `N` rows in the
inputs' non-empty clusters laid end to end (oldest input, then cluster,
then slot), the slots `⌊i · N / S⌋` for `i < S`, with `S = min(N, 32 ·
clusters)`. It reads one block per sampled block and one mention per
sampled slot. Each sampled row goes to its nearest centroid of the lineage
the merge would otherwise use. Against the target fill `N / clusters`, a
cluster is bloated when its sample share puts it above twice the target
(more than `2 · S / clusters` sampled rows), and tiny when, with
`N ≥ 4 · clusters`, its share is below a quarter of it (fewer than
`S / (4 · clusters)`). With neither, the output keeps that lineage.
Otherwise the output derives a new lineage, stored under its own id:

1. Tiny clusters are absorbed, the one with the fewest sampled rows first
   (the lower cluster on a tie), each into the cluster whose centroid is
   nearest it (the lower on a tie), which keeps its centroid.
2. Each bloated cluster is split by 2-means over its sampled rows, seeded
   with its first row and the row farthest from it, then 8 rounds of
   k-means. The halves are checked again, until no cluster is bloated, a
   cluster's rows cannot be told apart, or the lineage holds
   `4 · clusters` centroids.

The output encodes every row under the derived lineage; older generations
keep theirs, and a query scores each distinct lineage once. The choice is
stored with the output's first page, so a merge resumed after a restart
uses the same lineage. A lineage's centroid count is its own (the
`Lineage` record has always carried it), so the layout is unchanged. A
merge that starts past the oldest generation folds only recent rows and
keeps the lineage. The derivation is in the first page's commit, bounded
by `steps` like the training commit.

### Querying

Call `vector.query_ivf(tx, v, query, k, probes, filter)`. It returns the same kind
of hits as form A: exact scores, nearest first, with equal scores in
increasing primary key order. The query:

1. Reads the tail (`store.read_tail`) and scores its present rows exactly.
2. Spends one probe budget across all published generations. It scores
   each distinct lineage's centroids against the query once (by inner
   product for `Dot`, by distance for `L2`), ranks every generation's
   non-empty clusters together (score, then the older generation, then the
   lower cluster), and reads the best `probes` of these (generation,
   cluster) pairs, widened by a filter and continued outward while fewer
   than `k` candidates are found ("Filtered plans" below). With `G` live
   generations a query reads `probes` clusters in all, not `G · probes`.
3. Per probed cluster, quantizes the rotated query residual to 4 bits and
   builds a lookup table. One transaction-bound cursor streams the cluster's
   blocks in order. The integer FastScan kernel sums the lookup table over
   each block's sign plane, 32 vectors at a time.
4. Takes each vector's 1-bit estimate plus RaBitQ's error bound (ε0 = 1.9)
   as an upper bound. A vector whose bound cannot beat the 10 · k best
   extended estimates so far is pruned.
5. Skips a key the tail holds or a newer generation mentions. A survivor
   is kept. After the cluster's last block, one `store.fetch_many` reads
   the refinement sections that hold its kept slots, and each kept slot
   whose bound still beats the 10 · k best is scored with its 4-bit code.
   A block whose slots are all pruned, filtered or masked reads no
   refinement section.
6. Reranks the 10 · k best estimates exactly from their rows, read with
   `store.fetch_many`, and merges them with the tail's rows.

Until the projection has published, or when the Tx has no pin at its image
(a follower), the query scores every row exactly. A query of another
length is refused with `Dimensions(query length, dims)`. A code of another
length is refused when a row is folded (`Store(Limit(Value))`) or scored
(`Dimensions`).

A Tiered source is read through the image's own descriptor, also after
the source is demoted while its published image still pins Cold pages
(Store §1.14, §13.3).

### Cost

The kernel takes about 33 steps per vector at 768 dimensions. A query reads
the tail's rows and each generation's cluster fills, streams the planned
(generation, cluster) pairs, checks newer
generations' mentions for shadowed keys, and fetches up to 10 · k source rows
in one batch. A query in a `run` records reads of the projection row, the
tail's span, the fill ranges and the visited block ranges. Its result is
approximate: rows outside the probed clusters are not seen. The kill-check
numbers are in the lane report (store-vector-b-3-2-2774).

## Filtering

A query's `filter` is `Every`, or `Only(bits)` with a `std.bitset.BitSet`.
A row is allowed when its ordinal, `ordinal(key)` as declared, is below
`std.bitset.len(bits)` and its bit is set. An ordinal past the end is not
allowed, so an empty bitset allows no row. The ordinal reads only the key:
a row keeps its ordinal across overwrites, the tail and every generation,
and nothing stores it. A changed `ordinal` function applies to the next
query, with no rebuild.

The filter applies before scoring, not after the cut:

- Form A skips a disallowed entry before it checks or scores its code.
- Form B skips a disallowed tail row before it scores it. The key still
  masks the generations, so the row's old codes are not read either. A
  generation's slot is tested after its 1-bit bound and before the masks,
  the 4-bit estimate and admission, so the `10 · k` candidates and the
  exact rerank are all allowed rows. With no image, the exact scan skips a
  disallowed row before it reads its code.

When the scan is exhaustive, a filtered result is therefore the unfiltered
result with the disallowed rows removed. Form A is always exhaustive. Form
B is exhaustive with no image, when it chooses the exact scan below, or
when it probes every cluster and the allowed rows number at most `10 · k`.
There is no index per filter value. A filtered form B query reads the sign
plane of every block it probes, but only the refinement sections of the
allowed slots that survive the 1-bit bound.

### Filtered plans

A form B query under `Only(bits)` plans by the filter's selectivity. Let
`p` be the number of set bits, `N` the rows the published generations
index (the sum of their clusters' fills, read once per query), `C` the
number of non-empty clusters across all of them, `P` the caller's
`probes`, `d` the dimensions and `d'` the padded dimensions.

1. `p = 0`: no row is allowed. The query returns no hits and reads nothing.
2. Otherwise the query compares the bytes each plan reads. An exact scan
   reads every row's code and key, `E = N · (d + 8)`. Probing reads
   `S = min(N, max(⌈N · w / C⌉, ⌈N · k / a⌉))` slots of
   `d' / 8 + 36` bytes each (sign plane, popcount, three factors and key),
   plus the exact rerank of `min(10 · k, a)` rows of `d + 8` bytes, where
   `a = min(p, N)` and `w = min(C, W)`. When `E` is at most that
   probing cost, the query scores every row exactly, as with no image.
3. Otherwise the query probes the globally ranked (generation, cluster)
   pairs, best first, until `W = P · min(max(⌈N / p⌉, 1), 8)` of them have
   counted and the tail and the pairs probed so far have yielded at least
   `k` allowed candidates, or the pairs run out. A cluster counts once it
   yields an allowed slot that no newer key masks, or when it is read
   against a full list of `10 · k` candidates. A cluster the filter empties
   does not count, so a filter that allows only rows far from the query
   still gets `W` clusters' worth of them.

`Every` plans with `W = P` and the same rule. The plan reads only the fill rows and the
filter, so it is the same for every run of a query on one snapshot. Every
cluster probed costs steps; a query that would overrun the caller's step
budget stops with it, never with fewer probes than the plan chose.

## Laws

- `exact_top_k` runs seeded histories of puts, overwrites with the same
  code, deletes of present and absent rows, rebuilds and build steps. Each
  query runs inside the writing transaction or through a look after it. Its
  answer must equal the model's brute force: every present row scored with
  arithmetic written in the test, sorted by score and then key, and cut at
  `k`. The law fails if no query had a tie across the `k` boundary, or if no
  query met a build.
- `extremes` checks hand-computed scores at 127 and −128 for both metrics,
  and the `Dimensions` refusal.
- `ivf_recall` puts form A and form B on one table: 2,048 rows of 32
  dimensions around 16 centres, probed 4 clusters at a time. For both
  metrics it checks four store states: before the first publication, after
  it, with a tail (the best row deleted, and another row moved onto the
  query), and after churn folded into delta generations and merged. In
  each state, a run and a look give one list. Every hit is a present row
  at its exact score, in rank order. Recall@10 against form A's k-th score
  is at least 0.95. Before publication, the list is form A's exactly. In
  the tail state, the moved row is first under L2. The law also imports two
  populations in key order and checks that a single probe returns the
  brute-force nearest row for a held-out query from the later population.
- `ivf_global_budget` folds 2,048, 512 and 128 rows of 32 dimensions
  around 16 centres into three live generations of one lineage and
  queries at 4 probes. Each query reads at most 4 clusters in all,
  counted as the distinct (generation, cluster) prefixes of its reads of
  `far.scan_blocks`, and recall@10 against form A is at least 0.95. Code
  that spends `probes` per generation reads more than 4.
- `ivf_drift` trains on 512 rows around 16 centres, then adds 2,048 rows
  around 8 centres with every coordinate in 40 .. 100, all of it on one
  side of the first centroids, and settles, which merges. Every cluster
  of the published generations then holds at most twice the target fill
  (2,560 rows over 16 clusters), and recall@10 against form A at 4 probes
  is at least 0.95 for queries from both populations. A merge that keeps
  the first lineage leaves the drifted rows in one or two clusters.
- `ivf_refine_reads` (`tests-charges.hirsel`) folds 64 rows of 1,024
  dimensions into one cluster (two blocks of eight refinement sections)
  and counts the look's reads of `far.refine`. A filter that allows no
  indexed row reads no section. A filter that allows exactly one row reads
  exactly one section and returns form A's filtered hit.
- `prefilter` puts both forms on a 512-row table with the non-identity
  ordinal `3 · key + 1` and a 1,000-bit filter that allows 26 rows (keys
  that would match past the bitset's end are not allowed). These queries
  probe all 16 clusters. Under L2 and Dot, before publication, after it,
  and in a run whose own writes delete the filtered best row and move an
  allowed row, a disallowed row and a row past the bitset onto the query:
  both forms' unfiltered lists over every row agree, and each form's
  filtered top 4 and top 10 equal its unfiltered list without the
  disallowed rows. The same holds for an empty filter. The law fails if no
  unfiltered top k held a disallowed row. After publication, form B also
  runs at 2 of 16 probes with k 10 under filters that allow 25%, 10%, 1%
  and 0.1% of the rows (at least one), each drawn at random and taken as
  the rows form A ranks last for the query. Each returns `min(k, allowed)`
  allowed rows at their exact scores, and recall@10 against form A's
  filtered list is at least 0.95 for each selectivity and kind. A filter
  with no bit set makes no Store read.
- `ivf_shapes` (`tests-shapes.hirsel`) builds form B at 1, 7, 65, 128 and
  768 dimensions, with 1 to 32 clusters and 512 to 3,000 rows, under both
  metrics. The exact scan must equal a brute-force ranking, and recall@10 at
  the probes each case names is at least 0.95.
- `ivf_equal_rows` indexes 300 rows that are all zero, all one vector, or
  half each. Over every cluster the full list is the brute-force ranking with
  ties in key order, and one probe still returns ten hits.
- `ivf_power_cut` stops a simulated disk before each write or barrier of a
  fold, merge and checkpoint in turn, cuts its power, and reopens the store.
  Both forms must then return every committed row and no other, before and
  after the build finishes.

Codes are `List[i8]` and scores are exact integers, so NaN and infinity cannot
reach a query. No law covers them.
