# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1d.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1d.s`
Positive `ldnt1d` regression shared by SVE and SME. Visible legal cases are base `[x0]`, `mul vl` offsets, and scalar+scalar `lsl #3` indexing, with exact encodings and unknown-disassembly checks covering parser, encoder, and decoder integration.
