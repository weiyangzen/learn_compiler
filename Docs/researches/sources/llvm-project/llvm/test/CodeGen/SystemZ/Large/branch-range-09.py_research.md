# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-09.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-09.py`
Tests 32-bit compare-logical-and-branch range handling using `icmp ult`. Output checks split between `clrjl` and `clr + jgl`, showing how unsigned compare-branch fusion is relaxed under large distances.
