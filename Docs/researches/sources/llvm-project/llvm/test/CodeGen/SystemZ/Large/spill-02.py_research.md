# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/spill-02.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/spill-02.py`
More complex spill stress test where both source and destination frame indices are out of MVC range and emergency spill slots are needed. It combines a large `alloca`, many live registers, a conditional block split, and a spilled incoming argument to validate the backend’s emergency-address materialization and restore sequencing.
