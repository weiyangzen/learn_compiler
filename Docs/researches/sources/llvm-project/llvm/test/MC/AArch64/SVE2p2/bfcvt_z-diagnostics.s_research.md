# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvt_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvt_z-diagnostics.s`
Negative validation for predicated `bfcvt` under `+sve2p2`. It checks invalid operands, invalid width combinations, restricted predicates `p0..p7`, and the special “unpredictable after movprfx” diagnostic, so it covers both operand semantics and MC hazard checking.
