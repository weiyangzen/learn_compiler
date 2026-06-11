# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-06.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-06.py`
64-bit version of compare-immediate range testing, checking `cgijl` versus `cghi + jgl`. Again the visible risk is off-by-one range boundary behavior, and the comments codify one conservative missed compact form.
