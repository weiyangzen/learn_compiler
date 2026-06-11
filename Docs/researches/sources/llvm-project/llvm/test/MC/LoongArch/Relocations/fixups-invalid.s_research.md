# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fixups-invalid.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fixups-invalid.s`
Purpose: rejects unsupported 1-byte and 2-byte data relocations. Important symbols are `.byte foo` and `.2byte foo`, both expected to fail identically on LA32 and LA64. Role: documents current relocation support boundaries in MC. Risk/study note: the TODO is implicit here; data-reloc support begins at 4-byte forms elsewhere.
