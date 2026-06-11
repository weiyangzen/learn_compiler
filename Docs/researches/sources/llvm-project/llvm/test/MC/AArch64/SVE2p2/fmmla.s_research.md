# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fmmla.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fmmla.s`
Positive `fmmla` coverage requires both `+sve2p2` and `+f16mm`, and the expected failure string reflects both features. It validates several destination/source register numbers and shows that an unpredicated `movprfx z0, z7` before `fmmla` is legal, which is the key integration distinction from the diagnostics file.
