PRIMER is:

- Deterministic
- Local CLI/library
- No networking
- Zero unsafe

---

## Threat Model

- Integer overflow → mitigated via checked_mul
- DoS via large n → result vector proportional to π(n)
- Out-of-bounds → runtime checks in debug mode

---

Not for cryptographic key generation.