# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionsMIR.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionsMIR.cpp`
Deletes MIR instructions while repairing SSA uses enough to keep MIR verifiable. Core logic is `extractInstrFromFunction`: mark deletable non-terminator/non-frame-setup-destroy instructions, redirect uses of removed virtual-register defs to dominating prior defs or synthesize `IMPLICIT_DEF`/`G_IMPLICIT_DEF` in the entry block, then erase the instructions. Dependencies include `MachineDominatorTree`, `MachineRegisterInfo`, and target instruction info. Risks are correctness/quality of synthesized replacements and dominance-based heuristics, but this is one of the more sophisticated MIR reducers.
