# Simulation code for `cofailure-eprocess-2026-11`

Copy of `dgp.py`, `eprocess.py`, `run_experiment.py`, `run_qsweep.py` and
`results_qsweep.csv` from `lyra-claude/evalue-sheaf@448d63b` (private repo), the
commit that produced the figures in this paper. The only edit: `run_qsweep.py`
writes its CSV/PNG next to the script instead of an absolute path.

Method A here uses the fresh-pair within-block cyclic pairing, per-item factors,
and quadratic slack `delta_k = 2 * eps_k**2`. This is NOT the code in
`../../../evalue-workshop-paper/code/evalue/`, which belongs to the frozen
workshop paper and uses linear slack `delta = 2 * eps` with a whole-stream
derangement; that mirror does not reproduce this paper's tables.

```bash
python3 run_experiment.py   # Table 1 -> results.csv (~20 s)
python3 run_qsweep.py       # Table 2 -> results_qsweep.csv (~2 min)
```
Needs numpy (matplotlib optional, for PNGs). Seeds fixed (SEED=42), N=2000, R=500.

Reproduction check (2026-12-03): rerunning `run_qsweep.py` regenerates
`results_qsweep.csv` byte-for-byte, and it matches Table 2 (e.g. Q=5:
delta=0.00500, power 0.922; Q=80: power 0.264). `run_experiment.py` reproduces
Table 1's Method B and C rows and Method A's drift-null 0.000 exactly; Method A's
fixed-null Type-I is 0.006 (fixed lambda) / 0.010 (mixture). Table 1 previously
printed 0.000 there, a value carried over from the linear-slack code; corrected
2026-12-03 (see the Correction note in `main.tex`).
