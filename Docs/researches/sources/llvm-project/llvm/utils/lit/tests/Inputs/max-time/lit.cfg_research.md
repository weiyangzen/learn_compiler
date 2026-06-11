# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/max-time/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-time/lit.cfg`
Simple `ShTest` suite for both `.txt` and `.py`, adding `%{python}` from `sys.executable`. It exists to support overall `--max-time` testing with a Python-based sleeper. Risk/study note: the file uses `sys.executable` without importing `sys` in the visible snippet, so the surrounding lit execution environment must already provide `sys` or this config would error.
