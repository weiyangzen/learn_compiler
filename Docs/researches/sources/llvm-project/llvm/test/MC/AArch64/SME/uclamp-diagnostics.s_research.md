# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/uclamp-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/uclamp-diagnostics.s`
Negative test for `uclamp` operand typing and MOVPRFX hazards. It rejects mixed element widths across the three Z operands and checks the assembler’s special unpredictable diagnostic when `uclamp` follows a predicated `movprfx`. That second case is valuable because it captures instruction-pair semantics, not just standalone syntax.
