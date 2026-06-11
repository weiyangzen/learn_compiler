# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterDefs.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterDefs.cpp`
MIR pass that removes virtual-register defs from instructions, sometimes replacing them with `IMPLICIT_DEF`/`G_IMPLICIT_DEF` or deleting duplicate/unused def operands. It tracks kept vs deleted defs per instruction and handles required vs optional operands differently. Dependencies are MIR register APIs and `TargetInstrInfo`. Risks are instruction-shape sensitivity and the need to preserve mandatory operand counts; the code explicitly uses descriptor metadata to avoid illegal operand removal.
