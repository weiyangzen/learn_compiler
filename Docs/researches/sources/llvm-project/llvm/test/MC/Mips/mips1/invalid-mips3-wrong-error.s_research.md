# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips3-wrong-error.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips3-wrong-error.s`
- Purpose/coverage: MIPS1 regression test for MIPS3-only memory/atomic instructions (`ldl/ldr/scd/sdl/sdr` plus related loads/stores) that used to produce wrong diagnostics.
- Integration/risk/study notes: narrowly focused on error quality, not completeness; good companion to the fuller `invalid-mips3.s` feature-gating file.
