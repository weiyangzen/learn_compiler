# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/test_retry_attempts/test.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test_retry_attempts/test.py`
Same persisted-counter flaky script used across retry fixtures, succeeding on the fourth run. It exists to prove config-based retry attempts can convert initial failures into a pass. Risk is the same externally managed counter file.
