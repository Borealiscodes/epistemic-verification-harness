# 🚧 Under Construction — Epistemic Substrate & NDH Verification Harness (`v9.2-dev`)

> **⚠️ Status: Under Active Construction & Continuous Integration Hardening**  
> Unifies **`NDH-Research-Pilot`** and **`epistemic-substrate-lab`** (`v9.1` → `v9.2`) with **`g8t.is` MCP** for zero-float Rust capsule verification.

---

## 0. Epistemic Honesty & Author Background Disclosure

**Transparency Statement:** Developed by a **distributed systems researcher** using LLMs as drafting/auditing partners, followed by strict automated verification:
1. **Zero-`sorry` / Zero-`Admitted` CI Gate:** Compiles via **Lean 4** and **Coq** type-checking kernels.
2. **Adversarial Multi-Turn Auditing:** First- and second-order audits (`Audit.md` → `Volume1_ERRATA_v2.md`).
3. **Cross-Language Differential & Capsule Testing:** Validated via **Julia**, **C**, and external zero-float **Rust** primitives via `g8t.is` MCP (`sample_and_boundary80` + `_rdtsc` cycle benchmarking).

---

## 1. Architectural Scope: Formal Proofs & High-Dimensional Geometry vs. `g8t.is`

| Layer | Hosted Here (`epistemic-verification-harness`) | Delegated to `g8t.is` MCP (`8b-is/g8t-plugin`) |
| :--- | :--- | :--- |
| **Continuous & Real Analysis** | **Lean 4 + Mathlib** deductive proofs ($C^2$ rational floors, $\tanh$ eigenvalue enclosures, rank-deficit honesty $\rho < 1$). | Out of scope (enforces strict Zero-Float Law). |
| **Constructive Algebra & Bitplanes** | **Coq (Rocq)** proofs ($E_8$ Gosset roots, Horner Base-243 packing, $[19,15,3]_3$ parity distinctness, C-ABI extraction). | Out of scope (no interactive theorem prover kernel). |
| **80D Spectral & Holonomy Solvers** | **Julia** (`GeometricCage.jl`: Hermitian `dsyevd` $\Pi_{\mathrm{ND}}$ regularization, $\mathcal{O}(80)$ $SO(80)$ trace defect) + **C** (`int64` lattice shears). | Out of scope (targets compact scalar/small-buffer capsules). |
| **Zero-Float Rust Primitives** | Consumes verified capsules & publishes standalone decoders (`[19, 15, 3]_3` syndrome gate) for external audit. | `g8t_search_capsules` / `g8t_publish_capsule` (`#![forbid(unsafe_code)]`, 80-vector boundary proofs, quarantine screening). |

---

## 2. Core Mathematical Invariants & Second-Order Errata Obligations

Enforces the five tightened mathematical contracts from `Volume1_ERRATA_v2.md`:
* **2.1 Pole-Free $C^2(\mathbb{R})$ Rational Softplus Floor (§1.3):** $\psi_{\mathrm{rat,safe}}(r) := \delta_{\mathrm{floor}} + \frac{\eta}{\epsilon} \cdot \frac{\max(0, r)^3}{r^2 + \epsilon^2} \ge \delta_{\mathrm{floor}} > 0$.
* **2.2 Admissible Dual-Mode Spectral Regularizers $\Pi_{\mathrm{ND}}$ (§2.2):** Enforces $0 < \lambda < \frac{1}{2}$, $0 < \epsilon \le \frac{1}{2}$, $\lambda < 1 - \epsilon$, symmetric wrapping, and separation of $\Pi_{\mathrm{ND}}^{\mathrm{exp}}$ and $\Pi_{\mathrm{ND}}^{\mathrm{con}}$.
* **2.3 Non-Abelian Frame Holonomy & Geodesic Trace Defect (§2.1):** Bifurcates Abelian symplectic action phases from non-Abelian frame holonomy $\mathrm{Hol}_A(\gamma) \in SO(80)$, computing $\Delta_F(\gamma) := \sqrt{2\big(80 - \operatorname{tr}(\mathrm{Hol}_A(\gamma))\big)} \in [0, 4\sqrt{10}]$.
* **2.4 Shortened $[19, 15, 3]_3$ Ternary Hamming Parity Code (§3.2):** 4-trit systematic parity check $H \in \mathbb{F}_3^{4 \times 19}$ with $d_{\min} = 3$, packed into a 4-byte Base-243 frame.
* **2.5 Exact Fixed-Denominator Integer-Shear Symplectic Lattice Map (§3.3):** Unitriangular integer shears on $\Lambda_D := (D^{-1}\mathbb{Z})^{80} \times (D^{-1}\mathbb{Z})^{80}$ ($D = 2^{30}$) preserving exact discrete volume ($\det J_{\mathrm{discrete}} \equiv 1$).

---

## 3. Formal Proof Obligations Matrix

| Toolchain | Module | Theorem / Lemma | Formal Obligation Verified |
| :--- | :--- | :--- | :--- |
| **Lean 4** | `CurvatureEvolution.lean` | `psi_rat_safe_pos` / `contDiff` | $\forall r \in \mathbb{R},\; \delta_{\mathrm{floor}} \le \psi_{\mathrm{rat,safe}}(r)$ & $C^2$ smoothness across $r = 0$ |
| **Lean 4** | `A72_Lift_Invariants.lean` | `contractive_eigenvalue_bounds` | $\forall u \in \mathbb{R},\; 0 < \tanh(\operatorname{clip}(u, \lambda, 1-\epsilon)) < 1$ |
| **Coq** | `Ultra_Zeno_Rational_Math.v` | `psi_rat_safe_lower_bound` | Exact $\mathbb{Q}$ closure and denominator positivity $r^2 + \epsilon^2 > 0$ |
| **Coq** | `Holonomy.v` | `so64_to_so80_trace_defect_invariant` | $\Delta_F^{(80)}(\iota_{SO}(H_{\text{depth}}))^2 == \Delta_F^{(64)}(H_{\text{depth}})^2$ |
| **Coq** | `Base243_Ternary_Parity.v` | `H15_cols_projectively_distinct` | `vm_compute` proof that all 15 data columns are nonzero & non-collinear over $\mathbb{F}_3^4$ |

---

## 4. Repository Scaffolding

* **`formal/lean/`**: Lean 4 (`leanprover/lean4:v4.14.0`) proof modules (`CurvatureEvolution.lean`, `A72_Lift_Invariants.lean`).
* **`formal/coq/`**: Coq 8.19.2 extraction and proofs (`Ultra_Zeno_Rational_Math.v`, `Holonomy.v`, `Base243_Ternary_Parity.v`).
* **`runtime/c_abi/`**: C17 (`libchguard_enclave.so`) zero-allocation `__int128` integer-shear FFI.
* **`runtime/rust_gate/`**: Standalone `#![forbid(unsafe_code)]` zero-crate Rust capsule (`lib.rs` and `spherepop_gate.rs`).
* **`runtime/julia/`**: Julia 1.11 `GeometricCage.jl` for symmetric `dsyevd` $\Pi_{\mathrm{ND}}$ solver and trace defect validation.
* **`.mcp.json`**: Remote MCP config connecting to `https://g8t.is`.

---

## 5. Local Verification & CI Quickstart

```bash
# 1. Zero-sorry & Zero-Admitted Gate
grep -rnE '\b(sorry|Admitted)\b' formal/ && exit 1 || echo "Clean: no sorry/Admitted found"

# 2. Build & Verify Lean 4 & Coq Proofs
cd formal/lean && lake exe cache get && lake build && cd ../..
cd formal/coq && coq_makefile -f _CoqProject -o Makefile && make && cd ../..

# 3. Build C-ABI Enclave & Run Rust / Julia Tests
make -C runtime/c_abi test
cargo test --manifest-path runtime/rust_gate/Cargo.toml
julia --project=runtime/julia -e 'using Pkg; Pkg.test()'
```
