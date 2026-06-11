# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-elf-relocs.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-elf-relocs.s`
- Purpose: comprehensive ELF relocation syntax and emission test for AArch64, especially `:lo12:`/GOT/TLS/TLSDESC/auth relocation forms in instruction operands and data directives.
- Important symbols/configuration: multiple `RUN` lines for plain assembly, `-show-encoding`, and object reloc dump; covers `add`, `adrp`, many `ldr*` widths, `adr/ldr` GOT forms, `.hword/.word/.xword` relocations, TLS local-dynamic/local-exec/TLSDESC/authenticated variants, and local symbols `local0`..`local3`.
- Dependencies/integration role: critical integration test across parser syntax, fixup generation, ELF relocation mapping, ABI variant handling, and printer normalization of relocation expressions.
- Risks: dense and relocation-name specific; authenticated relocation support and local-symbol GOT behavior are easy regression points; some comments document subtle linker-stage constraints rather than assembler-only behavior.
- Study notes: this is the main reference for AArch64 ELF relocation spellings accepted by LLVM MC. The width-specific `LDST*_ABS/TPREL/DTPREL` blocks are especially instructive.
