# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-amvs.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-amvs.s`
Large sysreg table test for AMUv1 virtual offset registers and `AMCG1IDR_EL0`. It validates dozens of `AMEVCNTVOFFxx_EL2` and `AMEVCNTVOFF1xx_EL2` `msr`/`mrs` encodings under `+amvs` or `+v8.6a`, then checks readable/writable sysreg failures without the feature. Integration-wise this is mainly exhaustive register-name-to-encoding coverage.
