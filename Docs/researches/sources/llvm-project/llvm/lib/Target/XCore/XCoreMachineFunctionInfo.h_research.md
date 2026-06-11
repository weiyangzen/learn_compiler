# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreMachineFunctionInfo.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreMachineFunctionInfo.h`
Declares the target-private machine-function state for XCore. Important fields track LR/FP/EH spill slots, return-stack offset, varargs frame index, cached estimated stack size, and `SpillLabels`; public methods expose creation/getters plus `isLargeFrame`. It depends on `MachineFunctionInfo`, frame/basic-block types, and `CalleeSavedInfo`, and `XCoreTargetMachine::createMachineFunctionInfo` instantiates it for every function. Study note: the assertions in getters make initialization order visible and important during prologue/epilogue work.
