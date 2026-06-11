# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-11.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-11.py`
Tests 32-bit compare-logical-immediate-and-branch with pre-subtracted values (`sub` then `icmp ult`). The interesting visible detail is that the test deliberately forces the backend into `clfi`/`clijl` forms after arithmetic, not plain loads, so instruction sizing includes the subtract.
