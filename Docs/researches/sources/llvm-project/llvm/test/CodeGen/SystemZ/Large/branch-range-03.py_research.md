# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-03.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-03.py`
Large-range test for 32-bit compare-and-branch fusion (`crje` vs compare + branch). It generates sign-extended byte compares around a big middle block, verifying where the backend can keep compact compare-branch forms and where it must relax.
