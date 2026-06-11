# Research: sources/llvm-project/llvm/utils/release/findRegressions-simple.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/findRegressions-simple.py`
- Purpose: simpler regression checker for compile/exec pass states and runtime/compile-time deltas, with a hardcoded 5% timing regression threshold.
- Key symbols/config: `parse()` records `"compile state/time"` and `"exec state/time"` per test; `diffResults()` aggregates regressions, new passes, and removed tests before printing buckets.
- Dependencies / risks / study notes: uses bare regex parsing over log text and Python `math.isnan`; timing comparison only flags slowdowns above 5%; the `string.replace(...)` usage inside a debug print is a Python-2-era artifact; no formal test harness or structured output.
