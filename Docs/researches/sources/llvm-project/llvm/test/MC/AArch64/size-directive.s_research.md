# Research: sources/llvm-project/llvm/test/MC/AArch64/size-directive.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/size-directive.s`
Purpose: checks emission/printing of size-related directives and relocation-bearing data directives in an AArch64 section.
Important symbols/configuration: function symbol `aarch64_size` in custom section `.size.aarch64_size`; uses `.hword`, `.word`, `.dword`, `.xword`.
Dependencies/integration: verifies asm pretty-print normalization (`.dword` reprinted as `.xword`), object bytes, and symbol table entries.
Risks/study notes: despite filename, this is mostly about data width directives and symbol typing, not a `.size` directive expression.
