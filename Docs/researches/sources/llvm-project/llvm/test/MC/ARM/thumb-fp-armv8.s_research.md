# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-fp-armv8.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-fp-armv8.s`
Thumb FP Armv8 feature test covering FP16 bottom/top conversions (`vcvtb`/`vcvtt`), new rounding conversions (`vcvta/n/p/m`), `vsel*`, `vmaxnm`/`vminnm`, and `vrint*`. It uses conditional execution in IT blocks for some forms, so it also incidentally checks predicable encoding of these newer FP ops. Integration-wise this is a targeted Armv8 FP extension encoder suite.
