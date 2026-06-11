# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-shell-symlinks.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-shell-symlinks.py`
Simple integration test ensuring internal shell builtins behave correctly with symlinked directories, gated by `REQUIRES: symlinks`. It runs the dedicated suite and expects one PASS. Purpose is filesystem semantics around `rm`/path handling.
