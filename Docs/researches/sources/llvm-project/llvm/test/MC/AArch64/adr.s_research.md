# Research: sources/llvm-project/llvm/test/MC/AArch64/adr.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/adr.s`
- Purpose: positive relocation test for `adr` and `adrp` in ELF objects.
- Important symbols/configuration: checks plain symbol references and symbol-plus-constant forms, including constants written directly or folded from 64-bit arithmetic expressions.
- Dependencies/integration: `llvm-mc` object emission plus `llvm-objdump -r` relocation display; expects `R_AARCH64_ADR_PREL_LO21` and `R_AARCH64_ADR_PREL_PG_HI21`.
- Risks/study notes: the file shows what arithmetic the assembler can constant-fold into relocation addends without losing relocatability.
