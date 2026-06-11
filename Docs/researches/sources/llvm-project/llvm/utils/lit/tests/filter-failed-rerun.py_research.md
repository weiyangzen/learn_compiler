# Research: sources/llvm-project/llvm/utils/lit/tests/filter-failed-rerun.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/filter-failed-rerun.py`
Regression for `--filter-failed` not re-running tests that have since passed. It mutates a copied fixture so `fail.txt` becomes passing, reruns full lit, then verifies `--filter-failed` excludes it. Purpose is persistence semantics for prior-failure tracking.
