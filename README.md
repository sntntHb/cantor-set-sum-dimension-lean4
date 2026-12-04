# FORM-21941: Hausdorff Dimension of Infinite Sums of Null-Sequence Middle $\alpha_i$ Cantor Sets (Lean 4)

[![Verify Lean 4](https://github.com/sntntHb/cantor-set-sum-dimension-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/cantor-set-sum-dimension-lean4/actions/workflows/verify.yml)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234479-blue)](https://github.com/Okidoki9903/unsolved-science/pull/4479)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization and complete mathematical resolution of **Section 4.2, Question 4** from Justin Jacob, *Subsums of Null Sequences: A Survey and Open Questions* ([arXiv:2012.00813](https://arxiv.org/abs/2012.00813), `source/main.tex` line 225).

> **Note on Scope:** Section 4.1 Questions 1–3 of `arXiv:2012.00813` (compact-set achievement sets) are excluded from this repository.

## Problem Statement

Given null sequences $\alpha_i \to 0$ and $\lambda_i \to 0$, let $K_i$ be a middle $\alpha_i$ Cantor set with initial interval $[0, \lambda_i]$, and let

$$S = \left\{\sum_{j=1}^{\infty} x_j : x_j \in K_j\right\}.$$

Is it true that $\dim_H(S) = \sum_{i=1}^{\infty} \dim_H(K_i)$ generically, and if not, in what specific cases does equality hold?

## Summary of Results

We answer Question 4 completely under **both** conventions appearing in `arXiv:2012.00813`:

1. **Removed-middle-fraction convention** with $\alpha_i \in (0, 1)$ and contraction ratio $r_i = \frac{1-\alpha_i}{2}$:
   - Since $\alpha_i \to 0$ gives $r_i \to \frac{1}{2}$, every null sequence has $\dim_H(K_i) \to 1$ and $\sum_{i=1}^{\infty} \dim_H(K_i) = +\infty$, whereas $\dim_H(S) \le 1$ always holds (`removed_fraction_always_diverges`). Equality holds in **zero** cases.
2. **Contraction-ratio convention** with $\alpha_i \in (0, 1/2)$, where $\dim_H(K_i) = \frac{\log 2}{\log(1/\alpha_i)}$ (`cantor_set_dimH`):
   - **Genericity fails topologically (`comeager_divergence_in_c0`):** In $c_0 \cap (0, 1/2)^{\mathbb{N}}$ with the supremum norm, the set of sequences with $\sum_{i=1}^{\infty} \dim_H(K_i) = +\infty$ is comeager, whereas $\dim_H(S) \le 1$.
   - **Failure even when $\sum_{i=1}^{\infty} \dim_H(K_i) < 1$:** Equality fails in both strict directions:
     - **Dimension jump (`dimension_jump_counterexample`):** $\alpha_i = 2^{-2^{i+2}}$ and $\lambda_i = 2^{-(i+1)}$ yield $\sum_{i=0}^{\infty} \dim_H(K_i) = \frac{1}{2}$ while $S \supseteq [0, 1]$, so $\dim_H(S) = 1 > \frac{1}{2}$.
     - **Dimension drop (`dimension_drop_counterexample`):** $\alpha_0 = \alpha_1 = \frac{1}{9}$, $\lambda_0 = \lambda_1 = 1$ combined with a super-exponential tail $\alpha_i = 2^{-2^{i+4}}$, $\lambda_i = 2^{-2^i}$ ($i \ge 2$) yields $\dim_H(S) \le \frac{17}{32} < \frac{6}{10} + \frac{1}{32} < \sum_{i=0}^{\infty} \dim_H(K_i)$.
   - **Positive characterization and full realizability (`upper_bound_superexp`, `explicit_equality_family`, `every_dim_realizable_equality`):** Under super-exponential scale decay ($\lambda_k 2^{Ck} \le 1$ eventually for all $C \in \mathbb{N}$), we obtain $\dim_H(S) \le \sum_{i=0}^{\infty} \dim_H(K_i)$. Using a 2-adic disjoint-digit super-exponential construction $\alpha_k = 2^{-2^{\mathrm{idx}(k)+1}}$, $\lambda_k = 2^{2^{\mathrm{idx}(k)}} / (2^{2^{\mathrm{idx}(k)+1}} - 1)$, different $K_k$ occupy disjoint binary digit positions and achieve exact equality $\dim_H(S) = \sum_{k=0}^{\infty} \dim_H(K_k) = D$ for **every** admissible value $D \in (0, 1]$.

## Formalized Main Theorems (`CantorSetSumDimension.lean`)

All 9 exported theorems reside in [CantorSetSumDimension.lean](CantorSetSumDimension.lean) (9,279 lines, zero external imports, standard axioms `[propext, Classical.choice, Quot.sound]` only):

- `unit_interval_dimH_eq_one`
- `cantor_set_dimH`
- `removed_fraction_always_diverges`
- `comeager_divergence_in_c0`
- `dimension_jump_counterexample`
- `upper_bound_superexp`
- `dimension_drop_counterexample`
- `explicit_equality_family`
- `every_dim_realizable_equality`

See [REPORT.md](REPORT.md) for the complete mathematical proofs and formalization structure.

## Verification

```bash
lean CantorSetSumDimension.lean
python3 verify_all.py
```

Running `python3 verify_all.py` checks file hygiene, compiles `CantorSetSumDimension.lean` with Lean `v4.36.0`, verifies `#print axioms` on all 9 exported theorems, and cross-checks every explicit counterexample and 2-adic construction in Python.
