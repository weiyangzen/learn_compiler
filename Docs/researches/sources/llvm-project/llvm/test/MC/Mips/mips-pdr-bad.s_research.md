# Research: sources/llvm-project/llvm/test/MC/Mips/mips-pdr-bad.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-pdr-bad.s`
- Purpose/coverage: parser/diagnostic negative suite for MIPS procedure-descriptor directives: `.ent`, `.frame`, `.mask`, `.fmask`, and `.end`.
- Integration/risk/study notes: exercises missing operands, non-absolute expressions, extra tokens, and mismatched `.ent/.end` nesting; visible risk is that two comments use `AMS:` instead of `ASM:`, so those expected diagnostics are not actually checked by the declared `FileCheck` prefix.
