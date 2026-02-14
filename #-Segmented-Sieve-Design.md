The segmented sieve exists for one reason:

> Cache locality.

---

## Why Flat Sieve Slows Down

At n ≈ 10M:
- Bit array exceeds L1 (32KB)
- Inner loops cause repeated L1 misses
- Each prime touches entire array

---

## Segmented Strategy

1. Compute bootstrap primes up to √n.
2. Allocate 32KB segment buffer.
3. For each segment:
   - Clear buffer
   - Mark composites using bootstrap primes
   - Extract primes
4. Reuse buffer for next segment.

Working memory:
- Constant 32KB
- Never exceeds L1

---

## Performance Crossover

- n < 10M → flat slightly faster
- n > 10M → segmented wins
- Speedup grows with n

Segmented reduces variance at high n.