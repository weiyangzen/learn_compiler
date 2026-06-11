# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-08.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-08.py`
64-bit counted-loop counterpart using `BRCTG` and `AGHI`. It plays the same frame-size/range game as branch-range-07, but because 64-bit loads are larger the cutoff moves earlier, which is the core study point.
