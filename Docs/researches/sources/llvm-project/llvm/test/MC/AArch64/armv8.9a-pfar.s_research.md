# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-pfar.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-pfar.s`
Minimal sysreg encoding test for `PFAR_EL1`, `PFAR_EL2`, `PFAR_EL12`, and `MFAR_EL3`, each in both `mrs` and `msr` form. It integrates as a narrow regression for new fault-address register names and encodings, with low risk beyond accidental sysreg table collisions across EL variants.
