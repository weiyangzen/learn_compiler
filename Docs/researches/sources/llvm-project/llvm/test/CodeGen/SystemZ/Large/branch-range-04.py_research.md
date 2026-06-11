# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-04.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-04.py`
64-bit analogue of the previous file, using `i64` compares and checking `cgrje` opportunities. The comments explicitly note one unnecessarily long forward branch, so part of the test documents current conservative behavior rather than ideal output.
