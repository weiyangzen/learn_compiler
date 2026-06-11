# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceIRReferences.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceIRReferences.cpp`
MIR-only pass family that strips references back to IR. It can null out `MachineMemOperand` value pointers when they point at IR `Value`s, clear `MachineBasicBlock` IR basic-block associations, and clear `MachineFrameInfo` object-allocation names. Dependencies are MIR frame/object/memoperand APIs plus `MachineModuleInfo`; integration role is to reduce hybrid IR/MIR coupling. Risk is intentionally partial reduction: pseudo source values are preserved, and comments note missing support for other reference kinds.
