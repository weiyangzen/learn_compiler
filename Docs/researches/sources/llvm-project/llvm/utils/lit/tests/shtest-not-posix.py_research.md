# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-not-posix.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-not-posix.py`
POSIX-only regression for `not` handling of signal terminations. It expects one passing crash-inversion case and one failing normal-signal case. Purpose is distinguishing expected crash semantics from generic nonzero exits.
