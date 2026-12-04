### Principal Software Engineer | Formal Verification & High-Assurance Systems

I design and build high-assurance software and machine-checked verification tooling in **Lean 4**, pairing formal specifications, automated reasoning, and AI-assisted workflows so systems are verified before they ship.

#### Current Research

- **[acorn](https://github.com/rbeauchamp/acorn)** (MIT): Building a formally verified, runnable continual-learning agent in Lean 4 guided by the [Alberta Plan](https://arxiv.org/abs/2208.11173v3) and Rich Sutton's Options and Knowledge (OaK) architecture. Host-kernel correspondence, exact checkpoint round-trips, and modular Layer-0/Layer-1 primitives are machine-checked in Lean 4; the full continual-learning mission theorem remains open.

#### Lean 4 Verification & Specification Stack

| Repository | Focus |
|---|---|
| **[regula](https://github.com/rbeauchamp/regula)** | Strict, self-verified Lean 4 linter and parallel/sharded kernel cone replayer with formally proved soundness and totality checks plus an isolated adversarial closed-language gate. |
| **[lean-intent](https://github.com/rbeauchamp/lean-intent)** | Zero-dependency Lean 4 library for intent-first specifications: adequacy proofs (`O1`–`O5`), degenerate-subject rejection, blind second-model comparison, owner confirmation tracing, and compiled IR reachability. |
| **[lean-no-comments](https://github.com/rbeauchamp/lean-no-comments)** | Parser-backed ratcheted Lean 4 comment ban demonstrating strict TCB separation between a `lean-intent`-verified pure decision core and a parallel native CLI harness. |

#### Upstream Contributions

- Merged contributions to [leanprover/lean4#15474](https://github.com/leanprover/lean4/pull/15474) (Lake partial-target facet key resolution) and [lean-dojo/FloatLib#3](https://github.com/lean-dojo/FloatLib/pull/3) (Lean-core IEEE-754 unpacked `mul`/`div` rounding theorems).
