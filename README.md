# Erdős–Lovász–Tihany Conjecture `(4, 4)` for All Graphs with `α(G) ≤ 3` — Unconditional Computer-Free Proof and Lean 4.31.0 Formalization

[![Lean 4.31.0](https://img.shields.io/badge/Lean-v4.31.0-blue.svg)](https://lean-lang.org/)
[![Mathlib v4.31.0](https://img.shields.io/badge/Mathlib-v4.31.0-purple.svg)](https://github.com/leanprover-community/mathlib4)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**AI Disclosure:** Developed and formally verified with Google Antigravity; every theorem in this repository is machine-checked end-to-end by the Lean 4.31.0 kernel with zero `sorry`, zero `native_decide`, zero custom axioms, and zero compiler warnings.

---

## Main Results

The **Erdős–Lovász–Tihany Conjecture** (Erdős 1968; Erdős Problem `#628`) asserts that for every finite simple graph $G$ with $\chi(G) > \omega(G)$ and integers $s, t \ge 2$ satisfying $s + t = \chi(G) + 1$, there exists a partition $V(G) = A \sqcup B$ such that $\chi(G[A]) \ge s$ and $\chi(G[B]) \ge t$.

Among general pairs $(s, t)$, the conjecture is known for $(2,2)$, $(2,3)$, $(2,4)$ (Mozhan 1987; Stiebitz 1987), $(3,3)$ (Brown–Jung 1969), and $(3,4), (3,5)$ (Stiebitz 1988), leaving **$(s, t) = (4, 4)$** ($\chi(G) \ge 7$, $\omega(G) \le 6$) as the smallest open case with $s, t \ge 3$. By independence number, Balogh–Kostochka–Prince–Stiebitz (2009) and Wang–Yu (2020) settled all $(s, t)$ when $\alpha(G) = 2$, whereas prior results for $\alpha(G) \ge 3$ (e.g., Song 2019, 2022, 2026) required additional forbidden-hole hypotheses.

This repository provides a **completely unconditional, computer-free, end-to-end Lean 4.31.0 + Mathlib v4.31.0 proof** of two tightly coupled theorems:

1. **Unconditional Erdős–Lovász–Tihany `(4, 4)` for `α(G) ≤ 3` (`TihanySixteen.tihany_4_4_of_alpha_le_3`):**
   For **every** finite simple graph $G$ with $\alpha(G) \le 3$, $\omega(G) \le 6$, and $\chi(G) \ge 7$, there exist disjoint vertex subsets $A, B \subseteq V(G)$ such that $\chi(G[A]) \ge 4$ and $\chi(G[B]) \ge 4$.
   - **Zero** forbidden-hole or forbidden-subgraph assumptions.
   - **Zero** vertex-order exceptions.
   - **Zero** computer enumeration, SAT/ILP certificates, or `native_decide`.

2. **Sharp Chromatic Ceiling for `(K₄, I₄)`-Free Graphs (`TihanySixteen.k4_free_alpha_le_3_six_colorable` & `paley17_k4_free_alpha_le_3_chi_eq_6`):**
   Every finite simple graph $G$ with $\omega(G) \le 3$ and $\alpha(G) \le 3$ satisfies
   $$\chi(G) \le 6,$$
   and this bound is **exact**, attained by the Paley graph $QR(17)$ ($\omega = 3$, $\alpha = 3$, $|V| = 17$, $\chi(QR(17)) = 6$).

3. **Standalone Mathlib-Ready Graph Theory Infrastructure:**
   Alongside the main theorems, this repository contains complete, self-contained Lean 4.31.0 formalizations of several classical theorems not yet in Mathlib:
   - **Tutte–Berge Formula** (`GallaiEdmonds.exists_tutte_berge_barrier`) and the **Gallai–Edmonds Factor-Critical Hall Barrier** (`GallaiEdmonds.exists_gallai_barrier`),
   - **Gallai's Theorem (1963)** on the order of $k$-critical graphs with connected complement (`GallaiCritical.gallai_card_ge_of_critical_connected_compl`, `GallaiCritical.gallai_join_of_critical_le`), proved via Stehlík's (2003) extreme-coloring method,
   - **Small Classical Ramsey Numbers** $R(3,3) = 6$, $R(3,4) = R(4,3) = 9$, and $R(4,4) = 18$ (`TihanyRamsey`),
   - **Lovász's Cherry Lemma / Maximum-Degree-4 Coloring** (`TihanyTen.k4_free_10_maxdeg_le_4_four_colorable`),
   - **Computer-Free `srg(17, 8, 3, 4)` → Wagner Graph $V_8 = C_8(1, 4)$ Structural 6-Coloring** (`TihanySeventeen.k4_free_17_six_colorable`).

---

## Proof Architecture & Module Map

The entire formalization (~14,600 lines across 14 Lean files) compiles cleanly with `lake build` under Lean `v4.31.0` + Mathlib `v4.31.0`:

| Module | Lines | Core Verified Theorems |
| :--- | ---: | :--- |
| `TihanyRamsey.lean` | 495 | $R(3,3)=6$, $R(3,4)=R(4,3)=9$, $R(4,4)=18$; `tihany_3_t_of_alpha_le_3`, `tihany_4_t_of_alpha_le_3`, `tihany_4_4_of_has_K4_and_alpha_le_3`, `k4_free_alpha_le_3_bounds` ($n \le 17$, $\Delta \le 8$, $\bar{\Delta} \le 8$) |
| `TihanyBookColoring.lean` | 901 | `triangle_free_le_4_two_colorable`, `triangle_free_le_7_three_colorable`, `k4_free_le_8_four_colorable`, `k4_free_le_11_five_colorable`, `k4_free_le_14_six_colorable` |
| `TihanyNineAndFifteen.lean` | 789 | `k4_free_le_9_four_colorable`, `k4_free_le_12_five_colorable`, `k4_free_le_15_six_colorable` |
| `TihanyJoinSplit.lean` | 865 | `tihany_2_2`, `tihany_2_3`, join-splitting algebra (`isSplittable_join`, `tihany_4_4_of_join_3_4`, `tihany_4_4_of_join_4_3`) |
| `GallaiEdmonds.lean` | 1,620 | Complete Tutte–Berge theorem and Gallai–Edmonds factor-critical Hall barrier |
| `GallaiCritical.lean` | 1,057 | Complete Gallai's Theorem (1963) via Stehlík's (2003) extreme-coloring method (`seven_critical_le_12_is_join`) |
| `TihanySmall.lean` | 907 | Join cases `(3,4)`, `(2,5)`, `(1,6)` and unconditional `tihany_4_4_alpha_le_3_le_12` + `tihany_4_4_alpha_le_3_except_13_16_17` |
| `TihanyThirteen.lean` | 796 | Complete resolution of the critical boundary order $n = 13$ (`tihany_4_4_alpha_le_3_at_13`, `tihany_4_4_alpha_le_3_except_16_17`) |
| `TihanyTen.lean` | 1,339 | `triangle_free_le_8_three_colorable`, Lovász cherry `k4_free_10_maxdeg_le_4_four_colorable`, `triangle_free_5_two_col_or_c5`, `triangle_free_6_two_col_or_c5_clone`, `triangle_free_6_plus_one_deg4_three_col` |
| `TihanySeventeen.lean` | 2,384 | Computer-free proof at $n = 17$: `srg(17,8,3,4)` → Wagner $V_8 = C_8(1,4)$ → edge/non-edge bijection → spoke partition → `k4_free_17_six_colorable` and `tihany_4_4_alpha_le_3_except_16` |
| `TihanyDeg78.lean` | 1,481 | Degree 8 (`k4_free_10_deg_8`) and Degree 7 (`k4_free_10_deg_7`) coloring engines for $(K_4, I_4)$-free graphs on $10$ vertices |
| `TihanyDeg6.lean` | 755 | Degree 6 (`k4_free_10_deg_6`) coloring engine for $(K_4, I_4)$-free graphs on $10$ vertices |
| `TihanySixteen.lean` | 1,286 | Degree 5 (`k4_free_10_deg_5`), `k4_free_10_alpha_le_3_four_colorable`, `k4_free_13_alpha_le_3_five_colorable`, `k4_free_16_alpha_le_3_six_colorable`, **`k4_free_alpha_le_3_six_colorable`**, and **`tihany_4_4_of_alpha_le_3`** |
| `PaleySharpness.lean` | 146 | Explicit Paley graph $QR(17)$ on `Fin 17`: `paley17_no_K4`, `paley17_alpha_le_3`, `paley17_not_5_colorable`, `paley17_six_colorable`, and **`paley17_k4_free_alpha_le_3_chi_eq_6`** |
| `AxiomAudit.lean` | 30 | Independent `#print axioms` audit verifying strictly `[propext, Classical.choice, Quot.sound]` across all headline theorems |

---

## Independent Verification

Requirements: `elan` with Lean `v4.31.0` (`lean-toolchain`).

```bash
lake exe cache get
lake build
lake env lean AxiomAudit.lean
```

Every headline theorem depends **strictly** on the three standard Lean 4 / Mathlib axioms `[propext, Classical.choice, Quot.sound]` — with **0** `sorryAx`, **0** `Lean.ofReduceBool` / `native_decide`, and **0** compiler warnings.

---

## Historical Context & Attribution

- **P. Erdős (1968):** Problem 2 (Erdős–Lovász–Tihany conjecture), *Theory of Graphs (Proc. Colloq., Tihany, 1966)*, Academic Press, pp. 361–362. Also listed as [Erdős Problem #628](https://www.erdosproblems.com/628).
- **W. G. Brown & H. A. Jung (1969):** Case $(3, 3)$.
- **N. N. Mozhan (1987) & M. Stiebitz (1987, 1988):** Cases $(2, 4)$, $(3, 4)$, $(3, 5)$.
- **W. T. Tutte (1947), C. Berge (1958), T. Gallai (1963, 1964), J. Edmonds (1965):** Tutte–Berge formula, Gallai–Edmonds decomposition, and Gallai's theorem on $k$-critical graphs of order $\le 2k - 2$.
- **M. Stehlík (2003):** Short extreme-coloring proof of Gallai's theorem (*J. Graph Theory* 43, 101–104).
- **J. Balogh, A. V. Kostochka, N. Prince, & M. Stiebitz (2009):** Full Erdős–Lovász–Tihany conjecture for graphs with $\alpha(G) = 2$ (*Discrete Math.* 309, 3985–3991); refined by **Y. Wang & G. Yu (2020)** (`arXiv:2008.08017`).
- **Z.-X. Song (2019, 2022, 2026):** Results for $\alpha(G) \ge 3$ under forbidden-hole assumptions (*J. Graph Theory* 92, 2019; *Discrete Math.* 2022 survey; even-hole-free graphs `arXiv:2607.20376`).

**Scope Note:** This repository proves the **$(4, 4)$** case of Erdős–Lovász–Tihany unconditionally for all finite simple graphs with $\alpha(G) \le 3$ (together with the exact chromatic ceiling $\chi(G) \le 6$ for all $(K_4, I_4)$-free graphs). The general Erdős–Lovász–Tihany conjecture (arbitrary $\alpha(G)$ and general pairs $(s, t)$) remains open.

---

## License

- Lean 4 source code: [MIT License](LICENSE).
- Accompanying paper and documentation: `CC-BY-4.0`.
