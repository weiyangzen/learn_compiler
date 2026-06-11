# Research: sources/llvm-project/llvm/test/MC/X86/directive-quad.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/directive-quad.s`
Purpose: negative relocation test for `.quad`/`.8byte` on `i386`. Important symbols/config: `.quad foo` and `.8byte foo`, both expected to fail with “unsupported relocation type”. Integration role: checks object-format relocation sizing constraints rather than instruction handling; risk/study note: very small, but catches ABI-format misuse early.
