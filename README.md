Today's dominant AI paradigm trains offline on curated datasets and freezes at deployment, leaving a jagged intelligence that cannot adapt to the long tail of real-world experience. I am working on a different grand challenge: **agents that learn continually from one unbroken stream of raw experience in big worlds**, pursuing Rich Sutton's vision of **SuperIntelligence from experience** (OaK / Alberta Plan) with every algorithm and resource bound **formally verified in Lean 4**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img alt="Architecture map connecting Acorn to Lean Intent, Regula, Hard to Vary, lean-no-comments, and upstream Lean 4 contributions" src="assets/stack-light.svg">
</picture>

### Current Research

- **[Acorn](https://github.com/rbeauchamp/acorn)** (MIT): An open-source effort to discover, implement, and coherently compose the algorithms for a runnable, formally verified continual-learning agent in Lean 4. Guided by the [Alberta Plan](https://arxiv.org/abs/2208.11173v3), the [Big World Hypothesis](https://oaklab.ai/posts/the-big-world-hypothesis.html), and [Options and Knowledge (OaK)](https://oaklab.ai/posts/the-oak-architecture.html): temporally uniform online learning, fixed memory and per-step compute, no resets, no replay buffer, and no curated datasets. Host-kernel correspondence, exact checkpoint round-trips, and modular Layer-0/Layer-1 primitives are machine-checked in Lean 4; the core continual-learning discovery problems (loss of plasticity, selective credit assignment, runtime feature discovery, closed-loop utility feedback) and full mission theorem remain open.

### Lean 4 Verification & Explanation Tools

Pursuing verified AI with coding agents requires tooling that keeps proofs, specifications, and diagnoses honest:

| Repository | What it does |
|---|---|
| **[Regula](https://github.com/rbeauchamp/regula)** | Strict, self-verified Lean 4 linter and parallel/sharded kernel replayer that catches proof holes, unprofiled axioms, compiler-trusting shortcuts, and non-totality loopholes, with formally proved checks and an isolated adversarial gate. |
| **[Lean Intent](https://github.com/rbeauchamp/lean-intent)** | Zero-dependency Lean 4 library for settling specifications before coding: checks spec adequacy, rejects trivial/degenerate subjects, compares a blind second reading, tracks plain-English owner sign-off, and verifies compiled IR reachability. |
| **[Hard to Vary](https://github.com/rbeauchamp/hard-to-vary)** | Lean 4 and Antigravity plugin framework enforcing David Deutsch's hard-to-vary standard on mission-critical explanations across five obligations, routing between Formal Proof verification and Empirical causal/out-of-sample validation with a Lean-verified fail-closed report auditor. |
| **[lean-no-comments](https://github.com/rbeauchamp/lean-no-comments)** | Parser-backed Lean 4 comment-ban linter with downward-only ratchets for incremental day-1 adoption, separating a Lean Intent-verified pure decision core from a parallel native CLI harness. |

### Upstream Contributions

- [leanprover/lean4#15474](https://github.com/leanprover/lean4/pull/15474): Fixed Lake partial-target facet key resolution so package-elided, package-named, and module requests share unified build-store entries.
- [lean-dojo/FloatLib#3](https://github.com/lean-dojo/FloatLib/pull/3): Added Lean-core IEEE-754 unpacked `mul`/`div` rounding theorems with exact nearest-even real semantics for `Float` and `Float32`.
