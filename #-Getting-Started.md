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

Requirements

Rust 1.75+

x86_64 recommended for best performance

No external crates required for core sieve


---

## 3️⃣ Architecture-Overview.md

```markdown
# Architecture Overview

PRIMER contains two sieve implementations:

## 1. Flat Bit-Packed Sieve

- 1 bit per odd number
- Memory: n / 128 bytes
- Best for small-to-mid n
- Cache misses grow as n increases

## 2. Segmented Sieve

- Fixed 32KB working buffer
- Bootstrap primes up to √n
- Processes n in L1-sized windows
- Working memory constant regardless of n
- Scales cleanly beyond L1 limits

---

## Design Principles

- Avoid unnecessary abstraction
- Avoid allocation churn
- Explicit loops when mutating
- Iterator use only in read-only phases
- Pre-allocate result vector via π(n) upper bound
- Zero unsafe code