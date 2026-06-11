# Research: sources/llvm-project/llvm/test/MC/X86/Relocations/jcxz-loop-overflow.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/Relocations/jcxz-loop-overflow.s`
- Purpose: negative test for 8-bit PC-relative overflow on `jecxz`, `jrcxz`, `loop`, `loope`, `loopne`.
- Important symbols/configuration: alignment directives create precise distances; expected diagnostics include concrete out-of-range values like `253` and `-267`.
- Integration role and study notes: validates that LLVM computes displacement from end-of-instruction correctly for each opcode length. This is a targeted branch-fixup boundary test, not a general jump test.
