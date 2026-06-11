# Research: sources/llvm-project/llvm/utils/lit/tests/print-relative-path.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/print-relative-path.py`
Tests `--relative-paths` / `-r` printer behavior. It shows that ordinary PASS/FAIL lines remain suite-relative, while summary lists switch from `suite :: file` names to repository-relative `Inputs/...` paths when requested. Integration role is output formatting.
