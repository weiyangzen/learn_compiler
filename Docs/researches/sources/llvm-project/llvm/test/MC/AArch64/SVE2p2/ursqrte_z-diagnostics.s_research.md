# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/ursqrte_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/ursqrte_z-diagnostics.s`
Negative counterpart for `ursqrte`, again restricting legal widths to `.s`, enforcing `p0..p7`, and checking movprfx unpredictability. It follows the same validation model as `urecpe_z-diagnostics.s`.
