# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtx_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtx_z-diagnostics.s`
Diagnostics for `fcvtx` verify only the valid `s<-d` form is accepted, along with restricted-predicate and `movprfx` rules. This file’s scope is intentionally small because `fcvtx` exposes a single width relation.
