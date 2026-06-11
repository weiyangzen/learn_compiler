# Research: sources/llvm-project/llvm/test/MC/X86/XSAVEC-64.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XSAVEC-64.s`
- Purpose: 64-bit encoding test for `xsavec` and `xsavec64`.
- Important symbols/configuration: verifies plain vs REX.W alias forms and multiple addressing modes.
- Integration role: checks that 64-bit alias spellings map to the expected opcode prefixing.
- Risks/study notes: no invalid-form coverage; this is a narrow encoding regression file.
