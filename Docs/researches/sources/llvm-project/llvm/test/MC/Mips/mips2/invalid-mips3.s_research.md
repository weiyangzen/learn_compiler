# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips3.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips3.s`
- Purpose/coverage: broad MIPS3-on-MIPS2 negative coverage for 64-bit ALU/shifts, long FP conversions, `eret`, `lld/lwu`, and related additions.
- Integration/risk/study notes: compared with the MIPS1 version, it removes MIPS2-valid instructions from the reject set; useful for studying incremental ISA layering across MIPS generations.
