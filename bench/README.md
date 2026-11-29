# Raw f32 score benchmark

Build the standalone benchmark with a Hirsel driver that supports float SIMD.
Run these commands from the repository root. The staging directory keeps the
benchmark outside the bundled package workspace.

```sh
bench_dir=$(mktemp -d)
trap 'rm -rf "$bench_dir"' EXIT
cp core/programs/vector/bench/{main,reference,score}.hirsel "$bench_dir/"
cp core/programs/vector/bench/hirsel.hcfg.in "$bench_dir/hirsel.hcfg"
hirsel build "$bench_dir" --release --grant Clock --grant Stdout \
  --set build.root_limit=268435456 -o "$bench_dir/vector-bench"
"$bench_dir/vector-bench" dot 768 1024 64 1 verify
"$bench_dir/vector-bench" dot 768 1024 64 1 scalar
"$bench_dir/vector-bench" dot 768 1024 64 1 simd
```

The arguments are metric (`dot`, `l2`, or `cosine`), dimension, timed
repetitions, candidate count, starting element offset, and mode. The verification
mode prints the scalar and SIMD words for every candidate. The timing modes
print elapsed nanoseconds and a checksum after one warmup batch. Interleave the
scalar and SIMD modes with identical arguments. On x86, set `HIRSEL_ISA_CAP=2`
or `HIRSEL_ISA_CAP=3` to select the SIMD body.

Both arms use eight positive-zero accumulators, a balanced sum, and a scalar
tail. L2 negates the resulting squared distance. Cosine uses
`dot / (sqrt(a²) * sqrt(b²))` and yields canonical NaN for two zero norms.
The raw scores are confined to the benchmark and its bit-parity test.
