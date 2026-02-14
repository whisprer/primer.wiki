Welcome to the full technical reference for **PRIMER** — a bit-packed, cache-aware prime sieve in Rust.

PRIMER is built around a simple idea:

> Ancient algorithm. Modern hardware. Zero dependencies.

This wiki documents:

- Architecture decisions
- Performance characteristics
- Segmented sieve design
- Borrow checker translation lessons
- Benchmark methodology
- Security model
- Development workflow
- Historical and narrative background

---

## Quick Links

- 🚀 Getting Started
- 🧮 Algorithm Overview
- 🧠 Segmented Sieve Design
- 📊 Performance Deep Dive
- 🔬 Benchmark Harness
- 🔐 Security Model
- 🛠 Contributing
- 📜 License
- 🧾 Full Development Narrative

---

PRIMER intentionally remains:

- Single-file capable
- Zero `unsafe`
- Deterministic
- Memory predictable
- Cache-aware

If you're here to understand *why* it’s fast — start with **Architecture Overview**.
