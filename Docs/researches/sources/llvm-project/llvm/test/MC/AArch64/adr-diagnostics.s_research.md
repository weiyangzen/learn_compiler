# Research: sources/llvm-project/llvm/test/MC/AArch64/adr-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/adr-diagnostics.s`
- Purpose: negative diagnostics for `adr`/`adrp` relocatable-expression parsing.
- Important symbols/configuration: rejects unary minus on symbols, multiplication, addition of two symbols, and subtraction against an undefined symbol.
- Dependencies/integration: assembler expression parser and relocation-validity rules, not instruction encoding.
- Risks/study notes: this file documents a strict boundary: `adr`/`adrp` accept relocatable expressions, not arbitrary arithmetic on labels.
