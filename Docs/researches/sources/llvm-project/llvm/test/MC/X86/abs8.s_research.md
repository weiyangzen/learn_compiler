# Research: sources/llvm-project/llvm/test/MC/X86/abs8.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/abs8.s`
- Purpose: relocation test for `@ABS8` expressions in object output, not just raw instruction bytes.
- Important symbols/configuration: `foo@ABS8`, `(3+$foo)@ABS8`, and `($foo-4)@ABS8`; checks `R_386_8`, `R_X86_64_8`, and related `R_X86_64_32` relocations via `llvm-objdump -r`.
- Integration role: covers assembler expression lowering plus object-writer relocation selection on both i686 and x86_64 Linux triples.
- Risks/study notes: platform-specific relocation spelling is part of the contract here.
