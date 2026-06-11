# Research: sources/llvm-project/llvm/test/MC/X86/align-branch-variant-symbol.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/align-branch-variant-symbol.s`
- Purpose: verifies alignment logic does not pad in front of instructions whose operands are linker-rewritten variant symbols.
- Important symbols/configuration: `@PLT`, `@GOT`, and `@tlscall` forms on `call` and `jmp`; dual x86_64/i386 checks.
- Integration role: protects cooperation between assembler layout and linker/TLS relocation rewriting.
- Risks/study notes: these are especially fragile because the linker may change instruction shape later.
