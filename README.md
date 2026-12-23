# Vector search

Install this package with `hirsel add github:hirsel-lang/vector`.
Hirsel 0.5.0 or later supplies `std@1` and `store@1`.

`hirsel.ai/vector@1/vector` finds the rows of a `store` table nearest to a query
vector. Vectors are `List[i8]` codes. It has two forms. Form A is an exact
flat scan for small tables, up to about 10,000 rows. Form B is an IVF index
with RaBitQ codes for larger tables. A projector maintains it, and a query
scores its candidates exactly (Store 3.2). Both forms take a prefilter
bitset that restricts a query to some rows before it scores them
(Store 3.3).

## Visibility and embedding revisions

Use a separate Store database with its own tables and indexes for each
tenant. Build and query each IVF image inside that boundary. The bitset
`Filter` and text `allows` callbacks narrow relevance. They provide no
access boundary for scores. Other rows can change IVF training and probes.

For finer permissions, pass the distinct source keys authorized for the
transaction to `vector.query_visible(tx, table, keys, space, q, k, read)`.
The call deduplicates keys, fetches only those rows, and ranks current
embeddings exactly by dot product or negative squared L2, then encoded
key. It uses no shared centroids. The reader returns the current source
revision and optional `Stored` value. Return `None` to narrow relevance.
For more than 128 keys, the query reads successive groups of 128, 256,
512 and so on before ranking. Each group is dropped before the next so
a checkpoint miss can restart the read without repeating dot products.
The scoring pass reads at most 128 rows at once.
Missing keys and stale embeddings contribute no hit. A different space
or an invalid vector refuses the query. Timing can vary with other rows.

Store `Stored(source_revision, embedding)` on the source row. An
`Embedding` carries a list of f64 values and a `Space` with model,
model revision, dimensions, normalization (`Raw` or `Unit`) and distance
(`Dot` or `L2`). Unit vectors must have squared length within 0.00001
of one. Use Unit and Dot for cosine. Call
`vector.install(mut tx, table, key, space, stored, revision, replace)`
inside the write transaction. Supply the authoritative space, a revision
reader and a function replacing just the stored embedding. Advance the
source revision on every source change, including key reuse after deletion.
An absent or changed row returns `Stale` without writing. Invalid metadata
or values return `Invalid`. Deleting the source deletes the embedding.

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
a projection `name` (its tables are `name.blocks`, `.codes`, `.places`,
`.fills`, `.gens`, `.centroids` and `.rotated`) and registers its projector. The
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
  estimator's factors and the keys of the block's rows.
- It stores the raw codes beside the block, in sections of up to
  `4096 / dims` rows (at least 1, at most 32). A query scores a row from
  its section and reads only the sections that hold a row it kept.

The IVF layout is 7:

| Table | Key | Value |
|---|---|---|
| `name.blocks` | generation, cluster, first block | a run of up to 8 blocks end to end, each the factors, sign plane and keys of up to 32 rows |
| `name.codes` | generation, cluster, block, section | the rows' raw codes, end to end |
| `name.places` | generation, row key | the row's cluster and slot, or a mask |
| `name.fills` | generation | each non-empty cluster and its row count |
| `name.gens` | generation | its centroids' id, and the revision of `code`, `dims` and metric it was made with |
| `name.centroids`, `name.rotated` | id; id, cluster | the centroids, and each one rotated |

A run holds 8, 4, 2 or 1 full blocks, and a block that is not full is a run
of its own. As blocks fill, equal runs join, so a block is rewritten at most
three times after it fills and a cluster of 391 rows is 3 runs. Its row count
alone tells a query which runs to read.

A row's factors are three `f32` and a `u16`, in the order the scan leaves its
sums. They are rounded so that the bound they give is never below the exact
one, and a row the exact bound keeps is never skipped.

A Store that holds an older layout is refused, and nothing in it changes:

| Layout | Under `Open`, `declare_ivf` returns | Under `Migrate` |
|---|---|---|
| 6 (`name.runs`) | `Store(Missing("name.blocks"))` | `store.seal` returns `Undeclared("name.runs")` |
| 5 (`name.planes`) | `Store(Missing("name.blocks"))` | `store.seal` returns `Undeclared("name.planes")` |
| 4 (`name.planes`), 3 (`name.scan_blocks`) | `Store(Missing("name.blocks"))` | `declare_ivf` returns `Store(Schema(offset))`: `name.gens` has another row type |

To move such a Store, read its source rows with a program built on the
release that wrote it, and put them into a fresh Store. This release cannot
read them in place.

A delete is a mask. A merge writes each key's newest row among its
inputs, read from its stored code, and encodes it again under the output's
centroids. It writes a mask only when the merge may not drop masks.

Centroids are trained once, by 8 rounds of k-means on a reservoir of up to
`32 · clusters` rows sampled across the whole source. The projection name
seeds the sampler, so rebuilding the same source under the same name uses
the same sample. Training starts with the first sampled row as a centroid,
then takes the sampled row farthest from its nearest chosen centroid until
it has `clusters` seeds. Training runs at a generation's first write, when
no live generation has trained centroids and the source has at least
`4 · clusters` rows. The training commit's step budget covers the scan
and clustering. Until training, a generation uses one zero centroid.
A newer generation takes the newest trained centroids of the same `code`
revision and `dims`.

A merge from the oldest generation folds the whole index, and it
re-clusters when the data has drifted from the lineage. At its first page
it takes a stride sample of the inputs' rows: with `N` rows in the
inputs' non-empty clusters laid end to end (oldest input, then cluster,
then slot), the slots `⌊i · N / S⌋` for `i < S`, with `S = min(N, 32 ·
clusters)`. It reads the sampled rows' code sections, each once. Each sampled row goes to its nearest centroid of the lineage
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
uses the same lineage. A lineage has its own number of centroids. A
merge that starts past the oldest generation folds only recent rows and
keeps the lineage. The derivation is in the first page's commit, bounded
by `steps` like the training commit.

### Changing `code`, `dims` or the metric

A generation records the revision of the `code` function its codes came
from, `dims`, and the metric its factors are for. After one of them changes,
a query finds a generation made under another declaration and scores every
row exactly from the source. Its answers are correct, but it costs a scan of
the whole table. Ask for a rebuild once, after the declaration:

```
store.rebuild(mut db, vector.ivf_name(far))
```

`store.tend` then folds the source again under the new declaration and
trains new centroids. Queries stay exact until it publishes. Declare a new
`code` with `store.declare_migrate(mut db)`: on a Store reopened from disk,
`store.declare(db, Migrate)` returns `MigrationFault` when form A's index on
the same table changes with it.

Without a rebuild:

- A merge keeps its inputs' codes, so after a change of `code` or `dims` the
  scans do not end by themselves. If you go back to the first declaration
  before new rows are folded, the index is read again.
- A merge encodes for the metric in force, so after a change of metric alone
  the scans end once merges have taken in every older generation. When that
  is depends on the writes.
- A generation never holds codes of two functions or lengths. A fold left
  open across such a change, or a merge of generations from both sides of
  it, gives a void generation: it takes no more rows, and queries scan until
  a rebuild.

A program assembled without function revisions cannot see a change of
`code`. Rebuild after every one there, before the next query. It does see a
change of `dims` or the metric.

### Querying

Call `vector.query_ivf(tx, v, query, k, probes, filter)`. `probes` is how many
clusters it reads. Pass `vector.DEFAULT_PROBES`, which is 16, or your own number
("Choosing `probes`" below). An index with fewer clusters reads them all. It
returns the same kind of hits as form A: exact scores, nearest first, with equal scores in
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
3. Reads the runs of every cluster the budget is sure to reach with one
   `store.fetch_many`.
4. Until it holds `10 · k` rows, scores every allowed row of a cluster from
   its code. After that it quantizes the rotated query residual to 4 bits,
   builds a lookup table, and the integer FastScan kernel sums the table
   over each block's sign plane, 32 vectors at a time. A row whose 1-bit
   estimate plus RaBitQ's error bound (ε0 = 1.9) is below the worst score
   held is skipped.
5. Lets the rows left wait until there are `40 · k` of them or the read of
   step 3 ends, across clusters, then fetches their code sections with
   `store.fetch_many` and scores them exactly. A row that beats the list is
   admitted unless the tail or a newer generation holds its key. A block
   whose rows are all skipped or filtered reads no section.

   A section is 4,096 bytes. Where it holds less than a whole block (over 128
   dimensions), the sections with the highest bounds go first, in rounds of at
   least `10 · k`, `40 · k`, `160 · k`, … rows, and each round drops the rows
   that can no longer reach the worst score held. The number of waiting rows
   that starts a scoring grows by four each time.

The scores are exact, so nothing is reranked, and a query of a published
image does not read the source.

`vector.query_ivf_exact(tx, v, query, k, filter)` reads every cluster and
scores every allowed row. Its answer is form A's, in the same order. Use it
to measure the recall of a `probes` setting, or when a table is small enough.

Until the projection has published, when the Tx has no pin at its image
(a follower), or after `code` changed, both score every row exactly from the
source. A query of another
length is refused with `Dimensions(query length, dims)`. A code of another
length is refused when a row is folded (`Store(Limit(Value))`) or scored
(`Dimensions`).

A Tiered source is read through the image's own descriptor, also after
the source is demoted while its published image still pins Cold pages
(Store §1.14, §13.3).

### Cost

A query reads the tail's rows, one row of fills a generation, the centroids
and the runs of the clusters it probes, the code sections of the rows it
keeps, and the newer generations' places of the rows it would admit. In a
`run` it records those reads. Its result is approximate: rows outside the
probed clusters are not seen.

Median times on one core of two busy x86-64 machines under `L2`, `k` 10,
unfiltered, over clustered data in memory (recall@10 at least 0.998 at 1
probe and 1.000 at the others):

| Query | 10,000 × 128 | 100,000 × 128 | 2,000 × 768 | 10,000 × 768 |
|---|---|---|---|---|
| Clusters | 64 | 256 | 64 | 64 |
| 1 probe | 136–140 µs | | 102–104 µs | 331–350 µs |
| 4 probes | 254–271 µs | 387–400 µs | 434–468 µs | 710–761 µs |
| 16 probes | 415–457 µs | 776–801 µs | 1,142–1,178 µs | 1,427–1,624 µs |
| 64 probes | 912–965 µs | 1,916–1,967 µs | | 4.1–9.3 ms |
| `query_ivf_exact` | 2.2–5.2 ms | | 2.3–5.4 ms | |

A Store opened again from its checkpoint is slower: over 10,000 × 128 rows 1
probe takes 145–154 µs, 16 take 547–585 µs and 64 take 1,270–1,722 µs. At
768 dimensions 16 probes then run 4.4 times the instructions.

#### Choosing `probes`

`vector.DEFAULT_PROBES` is 16. How many of the true ten nearest rows that finds
depends on the data:

- On 34,800 SIFT rows (128 dimensions, 256 clusters) it finds 0.97 of them under
  `L2` and 0.98 under `Dot`.
- On 100,000 × 128 made-up rows that hardly form groups at all it finds about
  0.35. If your rows are like that, pass a larger number or call
  `query_ivf_exact`.

16 was chosen from measurements with at most 256 clusters. More rows alone do not
add clusters: `Shape` sets how many are trained. But a merge that finds the data
has changed can split clusters, up to four times that number, and each generation
not yet merged brings its own. 16 probes then read a smaller share of the index.
The same 34,800 SIFT rows, found at 16 probes and, in brackets, at 32:

| Clusters | 128 | 256 | 512 | 1,024 |
|---|---:|---:|---:|---:|
| `L2` | 0.990 (1.000) | 0.971 (0.995) | 0.931 (0.978) | 0.890 (0.956) |
| `Dot` | 0.983 (0.997) | 0.983 (0.997) | 0.981 (0.992) | 0.979 (0.994) |

So under `L2` with more than 256 clusters, pass more than 16. Tables with more
rows and that many clusters are not measured.

Fewer probes are cheaper and find less. On the SIFT rows with 256 clusters:

| Probes | 1 | 4 | 8 | 16 | 32 |
|---|---:|---:|---:|---:|---:|
| `L2`, found | 0.465 | 0.775 | 0.901 | 0.971 | 0.995 |
| `L2`, million instructions | 0.8 | 1.4 | 1.8 | 2.6 | 3.9 |
| `Dot`, found | 0.536 | 0.906 | 0.956 | 0.983 | 0.997 |
| `Dot`, million instructions | 0.9 | 1.4 | 1.7 | 2.2 | 3.1 |

To measure your own rows, compare with `query_ivf_exact`.

When tables are tiered, each batch of cold pages is one more attempt of the
query. With only the index's tables cold, a query of 6,000 × 128 rows took 2
attempts more at 1 probe, 4 at 4 and 6 at 16.

A write commits the source row alone. The index changes when `store.tend`
folds it, so its cost is `tend`'s, and one fold of many rows costs far less a
row than many folds. A one-row commit alone takes 0.06–0.14 ms. With the folds
and merges it causes, a write runs this many instructions and writes this
many bytes, a last checkpoint included, on average at 10,000 rows and 64
clusters:

| Write | 128 dimensions | 768 dimensions |
|---|---|---|
| Insert, folded at once | 33 M, 409 KB | 119 M, 1,849 KB |
| Update, folded at once | 36 M, 441 KB | 118 M, 1,847 KB |
| Delete, folded at once | 30 M, 413 KB | 105 M, 1,789 KB |
| 256 inserts, folded at once | 259 M, 938 KB | 814 M, 4,177 KB |

The bytes grow with the rows in the table, through merges (1,307 KB an insert
at 40,000 × 128), and not with the rows in a cluster. The index takes 290
bytes a row at 128 dimensions and 1,100 at 768, beside the source.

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
  generation's row is tested after its 1-bit bound and before its code is
  read, so the `10 · k` rows held are all allowed rows. With no image, the exact scan skips a
  disallowed row before it reads its code.

When the scan is exhaustive, a filtered result is therefore the unfiltered
result with the disallowed rows removed. Form A is always exhaustive. Form
B is exhaustive with no image, when it reads every cluster as below, in
`query_ivf_exact`, or when it probes every cluster and the allowed rows
number at most `10 · k`.
There is no index per filter value. A filtered form B query reads the sign
plane of every block it probes, but only the code sections of the allowed
rows that survive the 1-bit bound.

### Filtered plans

A form B query under `Only(bits)` plans by the filter's selectivity. Let
`p` be the number of set bits, `N` the rows the published generations
index (the sum of their clusters' fills, read once per query), `C` the
number of non-empty clusters across all of them, and `P` the caller's
`probes`.

1. `p = 0`: no row is allowed. The query returns no hits and reads nothing.
2. Otherwise the budget is `W = P · min(max(⌈N / p⌉, 1), 8)` clusters. It
   reads about `S = max(⌈N · min(C, W) / C⌉, ⌈N · k / a⌉)` rows, where
   `a = min(p, N)`. When that leaves at most `min(10 · k, a)` rows of the
   index unread, the query reads every cluster and scores every allowed row
   exactly, as `query_ivf_exact` does.
3. Otherwise the query probes the globally ranked (generation, cluster)
   pairs, best first, until `W` of them have
   counted and the tail and the pairs probed so far have yielded at least
   `k` allowed candidates, or the pairs run out. A cluster counts once it
   yields an allowed row that no newer key masks, or when it is read
   against a full list of `10 · k` rows. A cluster the filter empties
   does not count, so a filter that allows only rows far from the query
   still gets `W` clusters' worth of them.

`Every` plans with `W = P` and without step 2. The plan reads only the fill rows and the
filter, so it is the same for every run of a query on one snapshot. Every
cluster probed costs steps; a query that would overrun the caller's step
budget stops with it, never with fewer probes than the plan chose.

## Seeded quality

`quantized_quality` uses the 2,048 rows and 16 queries of `ivf_recall`
with squared L2, 32 dimensions and four probes out of 16. A separate
SplitMix64 stream starting at each seed plus 0xffaa adds offsets from
−3/8 to 3/8 in steps of 1/8 before nearest-integer quantization.
The independent baseline sorts all f64 distances, breaking ties by key.
Recall@10 counts exact top-ten keys recovered. Binary nDCG@10 uses those
same keys as relevant with discount 1/log₂(rank + 1). Both floors are 0.95.

| Candidate | Reference | Hits | Recall@10 | nDCG@10 |
| --- | --- | ---: | ---: | ---: |
| Exact i8 | Exact f64 | 154/160 | 0.9625 | 0.975369 |
| IVF i8 | Exact f64 | 154/160 | 0.9625 | 0.975369 |
| IVF i8 | Exact i8 | 160/160 | 1 | 1 |

Ingest writes eight batches of 256 rows. The coordinates occupy 32 bytes
per i8 vector or 256 bytes per f64 vector, excluding keys, metadata and
index overhead. Each exhaustive query compares 65,536 coordinates. The
IVF law checks the four cluster reads in the Store read set. These are
fixture results, with no latency or production recall guarantee.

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
  `far.blocks`, and recall@10 against form A is at least 0.95. Code
  that spends `probes` per generation reads more than 4.
- `ivf_drift` trains on 512 rows around 16 centres, then adds 2,048 rows
  around 8 centres with every coordinate in 40 .. 100, all of it on one
  side of the first centroids, and settles, which merges. Every cluster
  of the published generations then holds at most twice the target fill
  (2,560 rows over 16 clusters), and recall@10 against form A at 4 probes
  is at least 0.95 for queries from both populations. A merge that keeps
  the first lineage leaves the drifted rows in one or two clusters.
- `ivf_refine_reads` (`tests-charges.hirsel`) folds 64 rows of 1,024
  dimensions into one cluster (two blocks of eight code sections)
  and counts the look's reads of `far.codes`. A filter that allows no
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
  ties in key order, also from `query_ivf_exact`, and one probe still returns
  ten hits. The other form B laws compare `query_ivf_exact` with form A in
  every state they check.
- `ivf_code_change` changes `code` while a fold is open, merges across the
  change, reopens the store under the first function, and changes again.
  Until the rebuild every list is form A's. After it, queries read the index
  again at recall@10 of at least 0.95.
- `ivf_setups` and `ivf_setup_walks` change `code`, `dims` and the metric
  between puts, deletes, part folds, merges and rebuilds, in the orders known
  to have failed and in 16 generated ones. After every step the exact query
  must be the brute-force ranking and a query that reads every cluster must
  find at least 95% of the best rows. After the last rebuild the index must
  be read, with recall@10 of at least 0.95 at four probes.
- `ivf_bounds` compares the bound of every row of a block, near its centroid
  and far from it, with the RaBitQ bound worked out in `f64` from the vectors,
  at 32 to 2,048 dimensions under both metrics. It may never be below that
  bound, nor above it by more than the rounding allowed. The mask must agree
  with the bounds, and a block of fewer rows must give them the same ones.
- `ivf_old_layout` declares form B over the tables of layouts 3, 5 and 6 in
  turn. `Open` and `Migrate` refuse each as they refuse a Store that
  layout wrote, and the source rows stay readable under the old declaration.
- `ivf_power_cut` stops a simulated disk before each write or barrier of a
  fold, merge and checkpoint in turn, cuts its power, and reopens the store.
  Both forms must then return every committed row and no other, before and
  after the build finishes.

Codes are `List[i8]` and scores are exact integers, so NaN and infinity cannot
reach a query. No law covers them.
