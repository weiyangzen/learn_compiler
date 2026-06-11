# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-timeout/infinite_loop.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-timeout/infinite_loop.py`
A single `RUN:` line plus a busy infinite loop. Purpose is to create a test that only terminates through lit timeout/cancellation. Risk/study note: like the gtest timeout fixture, it intentionally burns CPU.
