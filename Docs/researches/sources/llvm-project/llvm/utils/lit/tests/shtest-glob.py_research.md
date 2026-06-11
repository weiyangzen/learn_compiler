# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-glob.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-glob.py`
Regression for glob handling in internal shell commands. It expects an `UNRESOLVED` TypeError for `echo` receiving a `GlobItem` and a failing `mkdir` case with per-file errors. Purpose is exposing current limitations/bugs around glob expansion.
