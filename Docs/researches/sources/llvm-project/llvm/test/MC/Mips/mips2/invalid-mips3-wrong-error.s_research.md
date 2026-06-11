# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips3-wrong-error.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips3-wrong-error.s`
- Purpose/coverage: MIPS2 regression test for MIPS3-only instructions where earlier failures produced the wrong message; mixes feature-gated ops (`ldl/ldr/scd/sdl`) with intentionally invalid register aliases (`$a5`, `$a7`) that should still diagnose as operand errors.
- Integration/risk/study notes: this file is as much about parse-stage precedence as ISA gating: invalid-register diagnostics should win when the token itself is bad.
