# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_2r_msa64.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_2r_msa64.s`
- Purpose/coverage: one-instruction MSA64-only encoding check for `fill.d`.
- Notes: Tiny but targeted coverage for the 64-bit-only lane width. It exists to keep 64-bit MSA-specific decoder/encoder support from regressing separately from the shared 32-bit suite.
