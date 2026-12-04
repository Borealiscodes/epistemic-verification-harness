#  ⚠️ Formalization and Cross pollination of math across ecosystems are not full provenance, lineage, or authoritative this map seeks to map concepts not arbitrate origination in complex ecosystems 

# Cross-Ecosystem Restriction Map & Domain Separation Audit: Spherepop-proof-attempt vs. NDH-Research-Pilot × epistemic-substrate-lab (v9.2)

Audited Artifacts:
1. Borealiscodes/Spherepop-proof-attempt (RFC-014–RFC-019, Beyond Parentheses, Dec 2026)
2. Borealiscodes/NDH-Research-Pilot (Volume1.md + Audit.md + Volume1_ERRATA_v2.md)
3. Borealiscodes/epistemic-substrate-lab (v9.1 → v9.2)
4. Upstream Capsule Arena: 8b-is/g8t-plugin (https://g8t.is)
Audit Date: December 4, 2026
Methodology: Zero-Prior First-Principles Domain Separation & Restriction Mapping

0. Executive Summary & Epistemic Boundary

A cross-repository audit reveals that Spherepop-proof-attempt and NDH-Research-Pilot × epistemic-substrate-lab are not redundant duplicates, nor should they be merged into a monolithic codebase. Instead, they represent orthogonal layers of a single verification architecture:
• Spherepop-proof-attempt governs control-plane concurrency, symbolic term rewriting, order-theoretic permission lattices, and append-only audit logs (SPHIST/1).
• NDH-Research-Pilot × epistemic-substrate-lab (v9.2) governs data-plane differential geometry (\(\mathbb{Q}^{80}\) / SO(80)), spectral conditioning (\(\Pi _{\mathrm{ND}}\)), E₈ lattice codecs, and exact integer-shear symplectic dynamics (\(\Lambda _{D}\)).
Forcing symbolic term-rewriting proofs (Gross–Knuth parallel reduction diamonds) into a Riemannian differential-geometry repo—or forcing 80-dimensional dsyevd Hermitian eigensolvers into a zero-float concurrent calculus kernel—creates severe category errors and toolchain bloat. They connect cleanly only at a narrow, fail-closed boundary (spherepop_gate.rs + SPHIST/1 refusal event emission).

1. Comprehensive Cross-Repository Comparison Matrix



| **Dimension** | **`Spherepop-proof-attempt` (`RFC-014`–`019`)** | **`NDH-Research-Pilot × epistemic-substrate-lab` (`v9.2`)** | **Relationship & Architectural Verdict** |
|---|---|---|---|
| **Primary Mathematical Domain** | Concurrent $\lambda$/circle calculus, Gross–Knuth confluence (**Thm 13.2**), 2-counter Minsky universality (**Thm 14.2**), permission lattices ($\pi^*_t(p)$, **Thm 15.4**), and log-ratio simplices (`clr`). | 80D Riemannian metric bundles ($\mathrm{Sym}^+_{80}(\mathbb{R})$), $SO(80)$ non-Abelian holonomy, $E_8$ Gosset roots, shortened $[19, 15, 3]_3$ ternary Hamming codes, and unitriangular integer-shear dynamics. | **Orthogonal Divergence.** Control-plane rewriting vs. data-plane state-space geometry. |
| **Core State Representation** | Immutable append-only event history $H$ (`Pop`, `Refuse`, `Bind`, `Collapse`) with SHA-256 hash chaining (`SPHIST/1`) and fuel budget $B \in \mathbb{N}$. | Fixed-denominator integer phase-space lattice $(\mathbf{Q}, \mathbf{P}) \in \mathbb{Z}^{160}$ ($D = 2^{30}$) and 4-byte Base-243 telemetry packets ($\mathbb{F}_3^{19}$). | **Complementary.** `NDH` computes states; `Spherepop` records provenance and enforces refusal. |
| **Rank-Deficit / Nullity Mechanism** | Embedding non-injectivity $\dim \ker E_\phi \ge V \cdot L - d_{\text{emb}}$ (`RFC-0014`) and Aitchison `clr` simplex projection. | Mathematical Honesty Constraint $\rho = r/N = 1 - k/N < 1 \implies \texttt{safe\_for\_inference = false}$ (`A72_Lift_Invariants.lean`). | **Isomorphic Principle.** Both formalize dimensional bottleneck loss to prevent hallucinated reconstruction. |
| **Fail-Closed Refusal Mechanism** | `Refuse(BUDGET_EXCEEDED)` emitted at fuel $B = 0$; permission attenuation $\pi^*_t(p)$ blocks unauthorized scope escape. | Opcode `0x0F` allostatic stasis triggered on $[19, 15, 3]_3$ syndrome failure ($H\mathbf{e} \not\equiv \mathbf{0}$), `int64` saturation, or $\rho < 1$. | **Exact Glue Seam.** `0x0F` stasis maps directly to a typed `Spherepop` `Refuse` event in `SPHIST/1`. |
| **Floating-Point Strategy** | Coq `Flocq` interval error bounds for IEEE-754 `Float64` / `BFloat16` Softmax underflow (`RFC-017`). | Strict bifurcation: zero floats in C/Rust/Coq ($\Lambda_D$ integer shears); explicit `Symmetric` `Float64` `dsyevd` in Julia (`GeometricCage.jl`). | **Compatible Separation.** `Flocq` bounds neural inference drift; `NDH` eliminates drift via integer shears. |
| **Active Proof Assistants** | Lean 4 (pure-`Init` stubs), Coq (`Stdlib` + planned `Flocq`), and Isabelle/HOL (`RFC0014NonInjectivity.thy`). | Lean 4 + Mathlib4 (`CurvatureEvolution.lean`, `A72_Lift_Invariants.lean`) and Coq (`Ultra_Zeno`, `Holonomy.v`, `Base243`). | **Prune Isabelle/HOL.** Consolidate on Lean 4 + Mathlib4 and Coq to halve CI maintenance. |
| **Upstream `g8t.is` Integration** | Delegates bounded scalar primitives (`u8`/`u16` exhaustive checks, 80-vector boundary proofs, `_rdtsc` cycles) — e.g., `believes_spherepop_pop_u64`. | Delegates scalar zero-float math helpers (e.g., `clamp_i64`, `q16_shr16_rne`) and publishes standalone $[19, 15, 3]_3$ Hamming syndrome gate for external audit. | **Shared Upstream.** Both consume verified `#![forbid(unsafe_code)]` Rust capsules via `g8t.is` MCP. |
| **Current CI Execution Status** | **Unrun in CI** (`.github/workflows` present as scaffolding; proofs are unexecuted $\mathbb{Z}^n$ toy stubs). | **Pre-CI Hardened** (zero-`sorry` Lean 4 / Coq theorems and `chguard_ffi.c` ready for `lake build` + `coqc` CI). | **Actionable Sync.** Deploy the unified two-stage CI runner across both repos immediately. |


2. Deep Mathematical & Computational Domain Separation (Where Things Diverge)

Attempting to unify the internal mathematics of Spherepop-proof-attempt and NDH-Research-Pilot violates domain boundaries. Below are the four non-negotiable separation walls:

2.1 Symbolic Rewriting & Permission Lattices (Spherepop Only)

• Mathematical Regime: Small-step and big-step operational semantics over nested circle terms t, complete development operators g(t) satisfying the diamond triangle property \(t \Rightarrow a \implies a \Rightarrow g(t)\) (Theorem 13.2), and monotonic history growth H ≤ H' (Proposition 6.2).
• Why NDH Is Excluded: Riemannian metric tensors \(g_x \in \mathrm{Sym}^+_{80}(\mathbb{R})\) and E₈ root lattices have no concept of α-equivalence, capture-avoiding substitution, or Minsky-machine non-halting adequacy (Theorem 14.2). Including Coq.Relations rewriting diamonds in NDH-Research-Pilot adds zero value to geometric conditioning.

2.2 Continuous Riemannian Conditioning & Non-Abelian Holonomy (NDH / epistemic-substrate-lab Only)

• Mathematical Regime: \(C^2(\mathbb{R})\) piecewise derivative gluing (\(\psi_{\mathrm{rat,safe}}(r)\)), dual-mode spectral endomorphisms (\(\Pi _{\mathrm{ND}}^{\mathrm{exp}}\) vs. \(\Pi _{\mathrm{ND}}^{\mathrm{con}}\)), and bi-invariant Frobenius chordal defects \(\Delta_F(\gamma) = \sqrt{2(80 - \operatorname{tr}(\mathrm{Hol}_A(\gamma)))}\) on SO(80).
• Why Spherepop Is Excluded: Concurrent calculus execution logs (SPHIST/1) are discrete combinatorial trees/DAGs. Importing Mathlib.Analysis.Calculus.ContDiff or LAPACK dsyevd eigensolvers into spherepop-kernel breaks deterministic replay and violates the Zero-Float Law of g8t.is.

2.3 Symplectic Phase-Space Integration vs. Fuel-Bounded Event Replay

• NDH Dynamics: Evolves continuous-limit trajectories on the discrete lattice \(\Lambda_D = (D^{-1}\mathbb{Z})^{160}\) via unitriangular integer shears \(\Phi_h = \Phi_h^{(3)} \circ \Phi_h^{(2)} \circ \Phi_h^{(1)}\) with exact time-reversibility (\(\mathcal{T} \circ \Phi_h \circ \mathcal{T} = \Phi_h^{-1}\)) and counting-measure preservation (\(\det J_{\mathrm{discrete}} \equiv 1\)).
• Spherepop Dynamics: Evaluates irreversible causal history growth \(H \vdash \langle t, B \rangle \Downarrow \langle v, B' \rangle\) where fuel B strictly decreases until normal form or Refuse(BUDGET_EXCEEDED). Time-reversibility is deliberately forbidden in Spherepop ("irreversible growth of an admissible history").

2.4 Error-Correcting Telemetry Codes vs. Cryptographic Hash Chaining

• NDH Wire Integrity: Protects 15-trit physical bitplanes against single-trit flips and arbitrary transpositions via a linear ₃ ternary Hamming code (\(H \in \mathbb{F}_3^{4 \times 19}\), \(d_{\min} = 3\)).
• Spherepop Log Integrity: Protects causal event ordering across distributed runtimes (Rust, Go, C, Python) via cryptographic SHA-256 hash chaining (verify_sphist_parity.py) and partial-order Meld bisimulation (Definition 9.1).

3. Overt Restriction Map: Where the Ecosystems Actually Glue

The only mathematically valid interface between Spherepop-proof-attempt and NDH-Research-Pilot × epistemic-substrate-lab is a stateless, zero-float, fail-closed boundary functor \(\mathcal{G} : \mathcal{S}_{\mathrm{NDH}} \to \mathcal{E}_{\mathrm{SPHIST}}\) implemented in spherepop_gate.rs:

<pre>
  
┌─────────────────────────────────────────────────────────────────────────┐
│ DATA PLANE: NDH-Research-Pilot × epistemic-substrate-lab (v9.2)         │
│  • Julia (GeometricCage.jl): Π_ND Hermitian dsyevd + Δ_F(γ) SO(80)      │
│  • C-ABI (chguard_ffi.c): (D^-1 Z)^160 integer-shear Leapfrog           │
│  • Coq / Lean 4: C² floor, tanh bounds, [19,15,3]_3 parity distinctness │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │  4-Byte Base-243 Packet (u ∈ F_3^19)
                                    │  + Rank Ratio ρ + Overflow Flag
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ GLUE SEAM: spherepop_gate.rs (#![forbid(unsafe_code)], Zero-Float)      │
│  1. Compute syndrome s_err = H · [u; s] mod 3                           │
│  2. Check 20th unused trit == 0, overflow == false, and ρ == 1          │
│  3. Emit deterministic verdict:                                         │
│       • PASS  ──► Pop / Bind admissible state transition into SPHIST/1  │
│       • FAIL  ──► Emit 0x0F Stasis ══ Refuse(INVARIANT_VIOLATION)       │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │  Typed SPHIST/1 Event Record
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ CONTROL PLANE: Spherepop-proof-attempt (RFC-014–019)                    │
│  • Appends Pop / Refuse event to SHA-256 hash-chained SPHIST/1 log      │
│  • Enforces permission lattice attenuation π*_t(p) & fuel budget B      │
│  • Verified externally via g8t.is MCP (80-vector boundary + _rdtsc)     │
└─────────────────────────────────────────────────────────────────────────┘

</pre>

Formal Specification of the Glue Seam (spherepop_gate.rs)

1. Domain Restriction (Zero-Float & Zero-Allocation): spherepop_gate.rs accepts only integer/rational descriptors ([u8; 4] Base-243 codeword, bool C-ABI overflow flag, and rational rank numerator/denominator (r, N)). Floating-point matrices from GeometricCage.jl never cross the boundary.
2. Syndrome & Honesty Predicate:
\(\mathcal{G}(\mathbf{w},\text{ok}_{\text{ffi}},r,N):=\begin{cases}\texttt{Admit(Pop)}&\text{if\ }H\mathbf{w}\equiv \mathbf{0}\mathinner{\;\left(\mod \,3\right)}\;\land \;w_{19}=0\;\land \;\text{ok}_{\text{ffi}}=\texttt{true}\;\land \;r=N,\\ \texttt{Refuse(0x0F)}&\text{otherwise.}\end{cases}\)
3. Why This Glue Holds:
	• NDH guarantees via Coq (H15_cols_projectively_distinct) and C17 (__builtin_add_overflow) that any wire corruption (\(w_H \le 2\)) or lattice saturation flips the predicate to false.
	• Spherepop guarantees via SPHIST/1 monotonic history laws (Proposition 6.2) that once Refuse(0x0F) is appended, no downstream Meld or Collapse step can erase the refusal or promote an rank-deficient (r < N) state.

4. Actionable Consolidation Rules (Eliminating Extra Baggage)

1. Drop Isabelle/HOL (RFC0014NonInjectivity.thy): Maintaining three proof assistants (Lean 4, Coq, Isabelle/HOL) triples CI complexity without adding assurance beyond Lean 4 + Coq. Keep Lean 4 (with Mathlib4) for continuous/order-theoretic proofs and Coq (with Flocq) for inductive rewriting and C/OCaml extraction.
2. Isolate spherepop_gate.rs as a Shared Zero-Crate g8t.is Capsule: House the ₃ syndrome checker and 0x0F → Refuse mapping in a single #![forbid(unsafe_code)], zero-dependency Rust crate verified by g8t.is MCP (g8t_publish_capsule), and import it into both repositories.
3. Enforce Two-Stage CI Across Both Repositories:
	• Stage 1 (< 30s): grep -rnE '\b(sorry|Admitted)\b' fail-closed check + cargo test (spherepop_gate.rs) + make -C runtime/c_abi test (-fsanitize=undefined) + python3 scripts/verify_sphist_parity.py.
	• Stage 2 (< 4m, cached): lake exe cache get && lake build (Lean 4 + Mathlib4) + coqc (Stdlib + Flocq) + julia --project -e 'using Pkg; Pkg.test()'.
