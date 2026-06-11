# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-nmi.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-nmi.s`
Positive smoke test for FEAT_NMI. It covers `mrs/msr ALLINT`, immediate form `msr ALLINT, #1`, and readable `ICC_NMIAR1_EL1`, verifying exact encodings under `+nmi` or `+v8.8a`. The integration role is straightforward feature-table and encoding validation.
