# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-elf-reloc-condbr.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-elf-reloc-condbr.s`
- Purpose: validates ELF relocation type selection for conditional branches under LP64 and ILP32 AArch64.
- Important symbols/configuration: single `b.eq somewhere`; `RUN` compares `R_AARCH64_CONDBR19` vs `R_AARCH64_P32_CONDBR19`.
- Dependencies/integration role: ties assembler fixup lowering to ABI-specific relocation names.
- Risks: only one relocation family is covered.
- Study notes: good minimal example of how ILP32 affects relocation namespace without changing source syntax.
