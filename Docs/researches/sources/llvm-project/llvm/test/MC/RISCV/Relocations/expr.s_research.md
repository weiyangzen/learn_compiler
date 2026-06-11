# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/expr.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/expr.s`
Purpose: tests relocatable expressions with explicit addends in branch/jump forms and how relaxation preserves relocations for link-time resolution. Important symbols are `.LBB0`, `.LBB1`, `.LBB2`, and external `relax`; forms include `jal .LBB0+16`, `beq ... .LBB1+32`, and compressed jumps. Integration role: checks that MC accepts symbolic-plus-constant targets and emits proper relocation kinds (`CALL_PLT`, `JAL`, `BRANCH`, `RVC_JUMP`) when needed. Risk/study note: compressed local branches can fully resolve while external call sites stay linker-relaxable.
