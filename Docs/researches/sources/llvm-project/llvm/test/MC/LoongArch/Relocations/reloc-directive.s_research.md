# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/reloc-directive.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/reloc-directive.s`
Purpose: positive coverage for the `.reloc` directive with symbolic addends, raw numeric addends, standard LoongArch relocation names, and BFD aliases. Important symbols are `.text`, `.data`, `foo`, and reloc types like `R_LARCH_NONE`, `R_LARCH_32`, `R_LARCH_TLS_DTPMOD32`, and `R_LARCH_IRELATIVE`. Role: ensures assembler-side relocation injection matches expected ELF entries. Risk/study note: this is directive plumbing, independent of normal instruction fixups.
