# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionsMIR.h

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionsMIR.h`
Declares the MIR instruction-deletion reducer. It exists as the public pass entry point. Study note: unlike many IR passes, this one contains substantial repair logic because MIR SSA invariants are stricter.
