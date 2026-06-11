# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvtnt_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvtnt_z-diagnostics.s`
Diagnostic test for `bfcvtnt`, concentrating on invalid source/destination widths, restricted predicates, and forbidden `movprfx` adjacency. Its exact messages make it the semantic guardrail for the much smaller positive encoding sample.
