# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-4.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-4.s`
Longer `idiv %eax` stream (`22` iterations) without shrinking the PRF. The interesting visible effect is near-saturation of `JIntegerPRF` (`63` max used of `64`) plus some RAT and scheduler stalls, so it studies natural pressure buildup rather than artificial size reduction.
