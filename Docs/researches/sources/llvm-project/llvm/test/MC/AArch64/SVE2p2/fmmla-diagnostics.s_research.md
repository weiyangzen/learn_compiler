# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fmmla-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fmmla-diagnostics.s`
Diagnostics for `fmmla` are short but specific: invalid element width and a distinct error when the instruction follows a predicated `movprfx`. That special-case movprfx rule is the main thing this file contributes beyond generic width checking.
