# Research: sources/llvm-project/llvm/test/MC/X86/AMX/amx-error.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/amx-error.s`
Purpose: negative semantic checks for AMX register distinctness constraints. It verifies several AMX compute instructions reject repeated `tmm` operands with `error: all tmm registers must be distinct`. Risk: diagnostics are exact and instruction-specific. Study note: this is not a parser failure; it is operand-validation logic in the X86 MC layer.
