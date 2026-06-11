# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-32.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-32.s`
Purpose: verify Intel-syntax parser canonicalizes 16-bit address expressions regardless of term order. Important symbols/config: `lea ax, [bp+si]` and `lea ax, [si+bp]`, both printing as `leaw (%bp,%si), %ax`. Integration role: tiny parser normalization check; risk/study note: focused on front-end expression parsing, not encoding variety.
