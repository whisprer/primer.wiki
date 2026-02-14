PRIMER can be compiled either:

## Standalone (no Cargo required)

```bash
rustc -C opt-level=3 -C target-cpu=native seg.rs -o seg
./seg
Run tests:

rustc --test seg.rs -o test_seg
./test_seg
With Cargo (for benchmarks)
cargo build --release
cargo run --release
cargo test
Expected Output
For n = 500,000:

π(n) = 41,538

Time: ~1–3ms (flat)

Memory: ~4KB (flat), 32KB (segmented)

