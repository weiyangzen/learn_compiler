# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.2a-mec.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.2a-mec.s`
Regression for FEAT_MEC sysregs (`MECIDR_EL2`, `MECID_P/A*`, `VMECID_*`, `MECID_RL_A_EL3`) plus `dc cigdpae`/`dc cipae` and their raw `sys` aliases. It checks encode/decode, feature gating, and fallback printing to raw sysreg/system forms; the obvious risk is alias divergence between mnemonic and raw `sys` spellings.
