# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32z.s`
Positive `/m`-predicated `frint32z` test with legal `movprfx` examples and normal encoding/unknown/roundtrip checks. The study point is the same structural split seen with `frint32x`: merge form can legally follow certain movprfx patterns.
