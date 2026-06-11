# Research: sources/llvm-project/llvm/test/MC/AArch64/arm32-elf-relocs.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm32-elf-relocs.s`
- Purpose: large ILP32 ELF relocation conformance test covering arithmetic, TLS, ADRP, load/store, and literal data relocations.
- Important symbols/configuration: checks printed syntax and emitted `R_AARCH64_P32_*` relocations for `:lo12:`, `:dtprel_lo12:`, `:tprel_lo12:`, `:tlsdesc_lo12:`, GOT/ADRP forms, and `.hword`/`.word` symbol references.
- Dependencies/integration: `llvm-mc` for ILP32 target, `llvm-objdump -r` for relocation inspection, and one encoding-level fixup check for a non-TLS `ldr q`.
- Risks/study notes: this file is effectively a relocation catalog for AArch64 ILP32 syntax. It is dense but high-value for ABI/toolchain work because it shows both accepted assembler spellings and exact relocation names.
