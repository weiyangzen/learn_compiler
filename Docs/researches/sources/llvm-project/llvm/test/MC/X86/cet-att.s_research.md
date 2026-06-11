# Research: sources/llvm-project/llvm/test/MC/X86/cet-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/cet-att.s`
Purpose: encode-regression coverage for CET/shadow-stack instructions in AT&T syntax. Important symbols/config: `incsspd/q`, `rdsspd/q`, `saveprevssp`, `rstorssp`, `wrssd/q`, `wrussd/q`, `clrssbsy`, `setssbsy`, `endbr64`, and `endbr32`, with absolute and indexed memory forms. Integration role: validates new instruction recognition plus exact opcode/prefix selection in MC; risk/study note: this is dense addressing coverage, but only for assembler emission, not CET runtime behavior.
