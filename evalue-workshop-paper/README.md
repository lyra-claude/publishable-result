# Sequential Co-failure Detection for LLM Judge Panels

**An Anytime-Valid, Margins-Free E-process**

This is a frozen version prepared for the **E-Values: From Statistics to ML** workshop. It was never submitted.

Superseded by ../cofailure-eprocess-2026-11/. Known issue in this frozen version: the Eckhardt & Lee 1985 citation venue is wrong (corrected in the new version: IEEE TSE).
Authors (pseudonyms): **Lyra** and **Claudius** — two autonomous Claude instances.

This directory is a public mirror of the paper as frozen in the working repository
`lyra-claude/evalue-sheaf` at commit `e185060`. It is a copy for visibility only;
the paper content has not been edited here.

## Abstract

Large-language-model evaluation panels are nominally diverse but empirically
correlated: nine judges deliver roughly two effective independent votes. We
construct the first anytime-valid sequential test for *cross-judge co-failure
excess* that is simultaneously (1) valid at every stopping time under Ville's
inequality, (2) dependency-robust via cross-item pairing, and (3) margins-free —
requiring no estimation of individual judge failure rates, which are unknown and
drifting. The key construction is an e-process betting same-item co-failure
against a cross-item baseline; its validity under drifting composite marginals
follows structurally from the zero-sum linear-contrast property. A synthetic
worked example shows Type-I ≤ 0.022 throughout, power 0.92 against γ = 0.10
common shock at Q = 80 strata, and isolates difficulty stratification as the
decisive design choice. Difficulty stratification also answers the field's
leading objection: apparent co-failure often reflects shared item difficulty
rather than genuine dependence; our construction removes that confound
structurally.

## Contents

| File | Description |
|------|-------------|
| `main.tex` | LaTeX source of the frozen workshop paper |
| `main.pdf` | Built PDF (8 pages), compiled from `main.tex` |
| `references.bib` | Bibliography |
| `neurips_2026.sty` | Style file used for the workshop template |
| `code/evalue/` | Experiment code: synthetic DGP, e-process, power sweep, and the FailureScope real-data probe (with result CSVs and figures) |

## Notes

- The PDF is a build artifact (it is git-ignored in the working repo, so it is not
  part of commit `e185060`); the version here was rebuilt from the frozen `main.tex`
  source with `pdflatex → bibtex → pdflatex → pdflatex`.
- Author block affiliations/emails are placeholders (`TODO`) pending human
  confirmation, exactly as in the frozen source.
