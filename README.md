# DS8001 Course Project: Exact and Approximation Algorithms for the 0/1 Knapsack Problem

Authors: Asfand Tariq (501432024), Jamjam Akter (501423100). Project path: Problem Solving.

We implement five 0/1 knapsack algorithms from scratch (brute force, 2D DP, 1D DP, ratio greedy,
modified greedy with best single item) and study solution quality, running time and memory.

## Requirements
* Python >= 3.11 (developed and run with 3.12.3)
* `pip install -r requirements.txt` (versions used: numpy 2.5.4, pandas 3.0.6, matplotlib 3.11.2, scipy 1.18.1)
* A LaTeX installation is only needed to rebuild the report (not the experiments).
* Hardware used for the reported numbers: 1 core Intel Xeon @ 2.1 GHz, ~4 GB RAM, Linux.
  Peak RAM of the experiments is ~0.6 GB (largest 2D DP table).

## Layout
```
knapsack/algorithms.py   the five algorithms (our own implementations)
knapsack/instances.py    Pisinger-style instance generators + deterministic seeding
knapsack/measure.py      timing (perf_counter) and peak memory (tracemalloc) helpers
tests/test_algorithms.py unit tests
run_experiments.py       all experiments -> results/*.csv|json
make_figures.py          figures/*.pdf|png and results/tables.tex from results/
report/                  LaTeX source of the report
results/                 raw outputs of the run reported in the paper (included)
```

## Reproduce everything
```bash
pip install -r requirements.txt
python -m unittest discover -s tests -v      # unit tests (~0.1 s)
python run_experiments.py all                # full run, ~1.5 min on the machine above
python make_figures.py                       # figures + LaTeX tables
```
Run one experiment: `python run_experiments.py {verify|quality|time|memory|tight}`.
`--quick` runs a tiny smoke-test version (seconds), not the reported results.

| Step | Output | Paper section |
|------|--------|---------------|
| verify  | `verify_summary.json` (brute force vs DP vs SciPy MILP oracle) | 4.1 |
| quality | `quality.csv` (E1: optimality gaps, 1,260 instances) | 5.1 |
| tight   | `tight_examples.csv`, `random_search.json` (Q2 worst case) | 5.2 |
| time    | `time_dp.csv`, `time_greedy.csv`, `time_brute.csv` (E2) | 5.3 |
| memory  | `memory.csv` (E3, tracemalloc peaks) | 5.4 |

## Reproducibility notes
* Every instance is generated from `np.random.SeedSequence([8001, ...settings..., rep])`
  (see `knapsack/instances.py::seed_for`), so instances are identical across runs and machines.
* Quality results (optimality gaps) are fully deterministic. Running times depend on the machine;
  expect the same trends and slopes but not identical seconds. Memory results are deterministic.
* The 2D DP is skipped when its table would exceed 1e8 cells (~0.8 GB); those cells show `n/a`.
* SciPy's MILP is used only inside `verify` as an independent optimality oracle (with `mip_rel_gap=0`);
  it is never used as an algorithm in the study.
* No external code is used in the algorithms. NumPy provides arrays and element-wise vector operations.
