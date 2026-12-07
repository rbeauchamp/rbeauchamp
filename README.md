I build open-source verification tools and formally verified agents in **Lean 4**, using machine-checked specs to catch bugs and proof loopholes before anything runs.

### Current Research

- **[Acorn](https://github.com/rbeauchamp/acorn)** (MIT): A runnable, formally verified continual-learning agent in Lean 4 learning from an unbroken stream in big worlds, guided by the [Alberta Plan](https://arxiv.org/abs/2208.11173v3) and Rich Sutton's Options and Knowledge (OaK) architecture. Host-kernel correspondence, exact checkpoint round-trips, and modular Layer-0/Layer-1 primitives are machine-checked in Lean 4; the full continual-learning mission theorem remains open.

### Lean 4 Tools

| Repository | What it does |
|---|---|
| **[Regula](https://github.com/rbeauchamp/regula)** | Strict, self-verified Lean 4 linter and parallel/sharded kernel replayer that catches proof holes, unprofiled axioms, compiler-trusting shortcuts, and non-totality loopholes, with formally proved checks and an isolated adversarial gate. |
| **[Lean Intent](https://github.com/rbeauchamp/lean-intent)** | Zero-dependency Lean 4 library for settling specifications before coding: checks spec adequacy, rejects trivial/degenerate subjects, compares a blind second reading, tracks plain-English owner sign-off, and verifies compiled IR reachability. |
| **[lean-no-comments](https://github.com/rbeauchamp/lean-no-comments)** | Parser-backed Lean 4 comment-ban linter with downward-only ratchets for incremental day-1 adoption, separating a Lean Intent-verified pure decision core from a parallel native CLI harness. |

### Upstream Contributions

- [leanprover/lean4#15474](https://github.com/leanprover/lean4/pull/15474): Fixed Lake partial-target facet key resolution so package-elided, package-named, and module requests share unified build-store entries.
- [lean-dojo/FloatLib#3](https://github.com/lean-dojo/FloatLib/pull/3): Added Lean-core IEEE-754 unpacked `mul`/`div` rounding theorems with exact nearest-even real semantics for `Float` and `Float32`.
