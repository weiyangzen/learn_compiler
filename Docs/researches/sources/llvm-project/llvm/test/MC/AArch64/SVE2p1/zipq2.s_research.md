# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq2.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq2.s`
Positive MC regression for `zipq2`, mirroring `zipq1.s` with the `q2` opcode field. Dependencies are `llvm-mc`, `llvm-objdump`, `FileCheck`, and `sed`; integration-wise it protects encoding tables, asm printer text, and feature gating for SVE2p1/SME2p1 zip-quarter operations.
