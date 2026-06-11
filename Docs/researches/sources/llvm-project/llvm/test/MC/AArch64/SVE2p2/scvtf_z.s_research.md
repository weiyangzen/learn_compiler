# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/scvtf_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/scvtf_z.s`
Positive `scvtf` coverage spans conversions to half, single, and double. Important symbols are the `/z` predicates and mixed integer source widths; integration role is to distinguish signed integer conversion encodings from nearby unsigned and FP-conversion families.
