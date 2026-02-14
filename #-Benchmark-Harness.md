Bench crate compares:

- PRIMER flat
- PRIMER segmented
- primes crate
- primal crate

---

## Compile

```bash
cargo run --release
Rules
Cross-verify prime counts

Panic on mismatch

25 iterations per n

Warmup runs discarded

Notes
primes crate uses trial division → 150–250× slower

primal uses wheel-30 → faster but heavier memory


---

## 8️⃣ Borrow-Checker-Lessons.md

```markdown
# Borrow Checker Lessons

Original C++:

- Read and write same array freely.

Rust iterator attempt:

- .filter() immutable borrow
- .for_each() mutable borrow
- Rejected

Solution:

- Explicit loops for mutation
- Separate sieve + collect phases

LLVM generates identical assembly.
Safety preserved.
