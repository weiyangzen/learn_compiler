# Research: sources/llvm-project/llvm/test/MC/AArch64/macho-adrp-missing-reloc.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/macho-adrp-missing-reloc.s`
Purpose: negative Mach-O rule that bare `adrp` targets must use an allowed relocation form. It expects `ADR/ADRP relocations must be GOT relative`; integration is Mach-O relocation policy enforcement, not generic instruction encoding.
