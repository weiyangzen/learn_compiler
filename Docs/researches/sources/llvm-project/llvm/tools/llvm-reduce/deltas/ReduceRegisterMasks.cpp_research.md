# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterMasks.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterMasks.cpp`
Simplifies custom MIR register masks by clearing preserved-register bits under Oracle control. It ignores predefined target masks from `TargetRegisterInfo::getRegMasks()` and rewrites only custom allocated masks. Dependencies are MIR operand/mask allocation APIs and target register info. Risk is MIR validity/semantic subtlety around calling-convention clobber sets, but the implementation avoids mutating named constant masks.
