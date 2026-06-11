# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/spill-01.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/spill-01.py`
Constructs enough live `i64` values to force out-of-range spill slots and verify that spills/reloads use `lay` plus `mvc` when MVC offsets exceed the direct frame range. The comments encode exact frame accounting assumptions, making them part of the test logic.
