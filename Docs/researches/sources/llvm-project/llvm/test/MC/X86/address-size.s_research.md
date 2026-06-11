# Research: sources/llvm-project/llvm/test/MC/X86/address-size.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/address-size.s`
- Purpose: direct byte-encoding test for address-size and operand-size overrides across `.code64`, `.code32`, and `.code16`.
- Important symbols/configuration: 16-bit addressing forms like `(%si)`, `(%bp,%di,1)`, `(%bx,%si,1)` and 64-bit/32-bit override cases; checks exact `0x67` and `0x66` usage.
- Integration role: stresses the assembler’s address-decoder/encoder matrix rather than the disassembler.
- Risks/study notes: concise reference for how LLVM encodes mixed mode/address-size cases.
