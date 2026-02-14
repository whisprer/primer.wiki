PRIMER builds on the classical:

## Sieve of Eratosthenes (276 BCE)

Core insight:
- Mark multiples starting at p²
- Stop outer loop at √n
- Complexity: O(n log log n)

---

## Optimizations Applied

### Odd-Only Representation
Skip all even numbers.
Mapping: index i → number 2i + 1

### Bit Packing
64 candidates per u64 word.

Memory reduction:
- Naive bool array: 1 byte per number
- PRIMER: 1 bit per odd number
- ≈64× reduction

### Kernighan Bit Extraction
Iterate set bits only:


w &= w - 1


### Integer isqrt()
Overflow-safe square root with Newton correction.