Key translation differences:

| C++ | Rust |
|------|------|
| ~0ULL | !0u64 |
| vector(count, value) | vec![value; count] |
| __builtin_ctzll | trailing_zeros() |
| implicit integer widening | explicit casts |

Rust requires:

- usize for indexing
- explicit loop scoping
- borrow lifetime clarity

Result: safer, equivalent performance.