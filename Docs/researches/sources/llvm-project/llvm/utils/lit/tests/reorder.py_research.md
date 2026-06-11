# Research: sources/llvm-project/llvm/utils/lit/tests/reorder.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/reorder.py`
Regression for smart ordering from `.lit_test_times.txt`. It copies a timing file into place, runs lit, checks the rewritten timing file ordering, and verifies that the slow/failing test runs first while new/unrecorded tests appear later. Integration role is timing-cache consumption and update behavior.
