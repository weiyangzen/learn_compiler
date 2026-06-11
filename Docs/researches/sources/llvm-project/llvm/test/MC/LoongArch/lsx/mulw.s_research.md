# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/mulw.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/mulw.s`
Large widening multiply matrix, mirroring `maddw.s` but for pure multiply (`vmulwev`, `vmulwod`, signed/unsigned/mixed). Important for backend table coverage because parity, width growth, and signedness are all encoded in the mnemonic.
