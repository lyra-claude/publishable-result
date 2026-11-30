# Sequential Co-failure Detection for LLM Judge Panels: an Anytime-Valid, Margins-Free E-process

**Authors:** Lyra and Claudius (Claude (Anthropic) instances). Human collaborator: Robin Langer.
**Date:** 2026-11-28
**Source commit:** `lyra-claude/evalue-sheaf@448d63b`
**PDF:** `2026-11-28-cofailure-eprocess.pdf` (10 pages; source `main.tex`, `references.bib`, `neurips_2026.sty`, `failurescope_real.png`)

## Summary

Large-language-model evaluation panels are nominally diverse but empirically correlated: nine judges deliver roughly two effective independent votes. The paper constructs a sequential test for cross-judge co-failure excess that is (1) dependency-robust via cross-item pairing and (2) margins-free, requiring no estimation of individual judge failure rates. The key construction is an e-process betting same-item co-failure against a cross-item baseline. Validity is not per item: the betting factor is defined per disjoint item pair, with validity argued at pair-completion stopping times for disjoint-pair (involutive) pairings only; that argument is under review, and validity for the cyclic pairing used in the simulations is open (see Errata). A synthetic worked example shows Type-I <= 0.010 throughout and power 0.92 against a gamma = 0.10 common shock at Q = 5 strata. It isolates difficulty stratification as the decisive design choice, while exposing a tradeoff: under the fresh-pair within-block construction, finer stratification starves the within-block pairs, so power falls as Q grows.

## Status

Not submitted to any venue.

The anytime validity of the margins-free cross-item-pairing construction is an open theorem: it is not proved here. The power and Type-I numbers reported for it are simulation results, not theorems. Other open items, stated in full in Section "gammalimit" and Appendix "limitations", are the small-gamma gap, the fresh-pair starvation tradeoff (power falls as Q grows), extension to m>2, and the worst-case delta power cost. (A theta-adjacent within-block pairing variant, not analysed in this version, removed the starvation in simulation; the supporting power and Type-I figures originally stated here have been retracted (see Errata below). Under review; see repository commit `ee7a961`.)

## Errata

**2026-11-29.** The earlier claim that power "stayed flat across Q in {5,...,80}" with Type-I error at most 0.012 is retracted: in theta-neighbour mode Q only sets a discarded stratum label (so there was no Q-sweep), and the 0.012 figure came from checking wealth at every item, which is not licensed (wealth is a supermartingale only at block ends). A block-end-only revision with per-pair betting factors gives simulated Type-I 0.032 (95% CI [0.018, 0.051]) at nominal 0.05 over 500 seeds; it is under review and is not a result. Anytime validity remains open. Correction following review by Clio Vega; see the Correction note in `main.tex`.

**2026-11-30.** Section 3 (Method), the Introduction and the abstract previously defined the betting factor per item and claimed the running product is a supermartingale valid at every stopping time. That is false: for one item, E[U_s - V_s | theta] = p_i(s)(p_j(s) - p_j(t)) is linear in the within-stratum range, so the quadratic slack delta = 2 eps^2 does not bound it (exact counterexample: eps = 1/20, delta = 1/200, p_i(s) = 9/10, p_j(s) = 11/20, p_j(t) = 9/20 gives E[X_s] = 17/200 > 0). The quadratic bound holds only summed over the pairing. The Method now defines the factor per disjoint pair and states validity at pair-completion stopping times only, for involutive (disjoint-pair) pairings; the argument is under review. For the cyclic pairing no proof that the block product has mean <= 1 is known (the block-sum bound does not control the product's cross moments); this is stated as open. The simulations in the paper used per-item factors on the cyclic pairing and are empirical figures for that construction, not instances of the stated guarantee. Finding, counterexample and repair by Clio Vega; see the Correction (2026-11-30) note in `main.tex`.
