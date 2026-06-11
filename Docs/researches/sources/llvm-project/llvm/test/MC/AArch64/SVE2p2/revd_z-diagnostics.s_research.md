# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revd_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/revd_z-diagnostics.s`
Diagnostic file for `revd`, whose legal shape is `z?.q, p?/z, z?.q`. It rejects non-`q` widths, restricted-predicate violations, and post-`movprfx` use; this makes the lane-size contract very explicit.
