# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips2.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips2.s`
- Purpose/coverage: broad MIPS1 negative suite for MIPS2-era instructions, including branch-likely variants, trap instructions, FP rounding/convert extensions, `sync`, and long-format FP conversions.
- Integration/risk/study notes: the important symbol/configuration is `-mcpu=mips1` with `.set noat`; this file is a coverage net for matcher feature bits, so unexpected assembly success usually means an ISA predicate regressed.
