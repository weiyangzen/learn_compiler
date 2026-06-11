# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x-diagnostics.s`
Negative test for `/m`-predicated `frint32x`, checking legal width classes and restricted `p0..p7` predicates. Unlike many `/z` diagnostics, it does not include movprfx failures, matching the positive file’s examples of legal movprfx use.
