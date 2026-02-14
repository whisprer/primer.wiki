All benchmarks:
- rustc release mode
- LTO enabled
- 25 iterations
- Median reported

---

## Summary

| n | Flat | Segmented | primal |
|---|------|-----------|--------|
| 500K | ~434µs | ~443µs | ~170µs |
| 10M | ~10ms | ~10ms | ~3.2ms |
| 50M | 66ms | 52ms | 30ms |
| 100M | 190ms | 137ms | 62ms |

primal wins raw speed via wheel-30.
PRIMER wins memory efficiency.

---

## Memory Comparison @ 50M

- PRIMER segmented sieve memory: 32KB
- primal sieve memory: ~6MB

Working memory difference: 187×.