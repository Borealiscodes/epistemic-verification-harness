# 🚧 Under Construction — Epistemic Substrate & NDH Verification Harness (`v9.2-dev`)

> **⚠️ Status: Under Active Construction & Continuous Integration Hardening**  
> This repository is an active cross-verification workspace unifying **`NDH-Research-Pilot`** (`Volume1.md` + Second-Order Errata) and **`epistemic-substrate-lab`** (`v9.1` → `v9.2`). Interfaces, proof obligations, and FFI bitplane layouts are undergoing active CI verification.

---

## 0. Epistemic Honesty & Author Background Disclosure

**Transparency Statement:** I am a **distributed systems researcher**, not a formally trained mathematician or type theorist. The mathematical frameworks, differential-geometric formulations, and formal proof obligations in this repository are developed iteratively using Large Language Models (LLMs) as drafting and auditing partners, and are then subjected to strict automated verification.

Because LLM-assisted mathematics can introduce subtle boundary errors, unstated parameter assumptions, or invalid proof steps, **no mathematical claim in this project is trusted on prose alone**:
1. **Zero-`sorry` / Zero-`Admitted` CI Gate:** Every continuous, spectral, and discrete invariant must compile cleanly through the **Lean 4** and **Coq** type-checking kernels.
2. **Adversarial Multi-Turn Auditing:** Every specification undergoes first- and second-order audits (`Audit.md` → `Volume1_ERRATA_v2.md`) to catch edge-case poles, symmetry violations, and overflow traps before code is merged.
3. **Cross-Language Differential Testing:** Runtime implementations in **C**, **Rust**, and **Julia** are treated as untrusted execution engines validated against shared deterministic test vectors generated from verified definitions.

---

## 1. Core Mathematical Invariants & Second-Order Errata Obligations

This harness enforces the five tightened mathematical contracts established in the Second-Order Audit (`Volume1_ERRATA_v2.md`):

* **1.1 Pole-Free \(C^2(\mathbb{R})\) Rational Softplus Floor (§1.3):** Replaces transcendental and Padé bounds with a pole-free, strictly positive \(C^2\)-smooth rational floor \(\psi_{\mathrm{rat,safe}}(r) := \delta_{\mathrm{floor}} + \frac{\eta}{\epsilon} \cdot \frac{\max(0, r)^3}{r^2 + \epsilon^2} \ge \delta_{\mathrm{floor}} > 0\).
* **1.2 Admissible Dual-Mode Spectral Regularizers \(\Pi_{\mathrm{ND}}\) (§2.2):** Enforces strict parameter admissibility, Hermitian pre-symmetrization, and separates expansive barriers from Banach contractions (\(L_{\mathrm{con}} = \operatorname{sech}^2(\lambda) < 1\)).
* **1.3 Non-Abelian Frame Holonomy & Geodesic Trace Defect (§2.1):** Bifurcates Abelian symplectic action phases from non-Abelian frame holonomy \(\mathrm{Hol}_A(\gamma) \in SO(80)\), utilizing the bi-invariant chordal trace defect \(\Delta_F(\gamma) = \sqrt{2\big(80 - \operatorname{tr}(\mathrm{Hol}_A(\gamma))\big)}\).
* **1.4 Shortened \([19, 15, 3]_3\) Ternary Hamming Parity Code (§3.2):** Uses a 4-trit systematic parity check \(H \in \mathbb{F}_3^{4 \times 19}\) with projectively distinct columns (\(d_{\min} = 3\)) packed into a 4-byte Base-243 frame.
* **1.5 Exact Fixed-Denominator Integer-Shear Symplectic Lattice Map (§3.3):** Evolves states \((\mathbf{Q}, \mathbf{P})\) on the fixed dyadic lattice \(\Lambda_D\) via unitriangular integer shears to eliminate rational denominator drift.

---

## 2. Formal Proof Obligations Matrix

Every merge to `main` must satisfy machine-checked proof obligations across **Lean 4** and **Coq (Rocq)**, covering \(C^2\) continuity, spectral eigenvalue bounds, rational closure, holonomy trace invariants, and Ternary Hamming code distinctness. *(Refer to the full repository files for detailed module theorems such as `psi_rat_safe_pos`, `contractive_eigenvalue_bounds`, and `H15_cols_projectively_distinct`.)*

---

## 3. Repository Scaffolding

```text
epistemic-verification-harness/
├── .github/workflows/ci.yml              # 4-stage CI: Zero-sorry grep, Lean 4, Coq, C/Rust/Julia tests
├── docs/Audit.md & Volume1_ERRATA_v2.md  # First- and second-order mathematical audits
├── formal/
│   ├── lean/                             # Pinned Lean 4 toolchain, Mathlib4 config & C² / spectral proofs
│   └── coq/                              # Coq build manifest, rational math, holonomy & Ternary Hamming proofs
├── runtime/
│   ├── c_abi/                            # Zero-allocation __int128 integer-shear Leapfrog & bitplane FFI
│   ├── rust_gate/                        # Zero-crate [19, 15, 3]_3 syndrome decoder & 0x0F stasis gate
│   └── julia/                            # Hermitian dsyevd Π_ND solver & O(80) holonomy trace defect
└── vectors/ternary_hamming_vectors.json  # Canonical 19-trit codewords and error fixtures
```
*(For complete directory trees and file-level layouts, inspect the repository structure in.)*

---

## 4. Toolchain & Dependency Manifest

* **Formal Verification Stack:**
  * **Lean 4:** `leanprover/lean4:v4.14.0` with `Mathlib4` pinned via `lake-manifest.json`.
  * **Coq (Rocq):** `8.19.2` (standard library `Coq.QArith`, `Coq.ZArith`, `Coq.Lists`, `Coq.extraction`).
* **Systems & Numerical Runtime Stack:**
  * **C Compiler:** `gcc >= 13` or `clang >= 17` (`-std=c17 -O2 -Wall -Wextra -Werror -fsanitize=undefined`, 128-bit `__int128`).
  * **Rust:** `rustc >= 1.82.0` (`edition = "2021"`, zero external crates).
  * **Julia:** `1.11.x` (`LinearAlgebra`, `Test` stdlibs).

---

## 5. Local Verification & CI Quickstart

```bash
# 1. Zero-sorry & Zero-Admitted Gate (must return empty)
grep -rnE '\b(sorry|Admitted)\b' formal/ && exit 1 || echo "Clean: no sorry/Admitted found"

# 2. Build & Verify Lean 4 Proofs (fetches prebuilt Mathlib cache)
cd formal/lean && lake exe cache get && lake build && cd ../..

# 3. Compile & Verify Coq Proofs
cd formal/coq && coq_makefile -f _CoqProject -o Makefile && make && cd ../..

# 4. Build C-ABI Enclave & Run Rust / Julia Differential Tests
make -C runtime/c_abi test
cargo test --manifest-path runtime/rust_gate/Cargo.toml
julia --project=runtime/julia -e 'using Pkg; Pkg.test()'
```
