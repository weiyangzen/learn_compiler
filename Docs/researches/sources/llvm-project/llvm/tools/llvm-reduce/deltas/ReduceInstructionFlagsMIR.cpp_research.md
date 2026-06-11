# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionFlagsMIR.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionFlagsMIR.cpp`
MIR counterpart to IR flag stripping. It simply clears `MachineInstr` flags wholesale when selected. Dependencies are MIR instruction iteration and `MachineModuleInfo`; integration role is a coarse MIR simplifier. Risk: flags are not reduced individually, so useful distinctions may disappear abruptly.
