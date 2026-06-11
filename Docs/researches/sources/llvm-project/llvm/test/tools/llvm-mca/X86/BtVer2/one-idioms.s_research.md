# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/one-idioms.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/one-idioms.s`
Large collection of `pcmpeq*` and `vpcmpeq*` self-compares described as dependency-breaking one-idioms. Unlike zero idioms they still consume vector resources and allocate FP register mappings; the visible `FIXME` notes llvm-mca handling is imperfect, so this file is both documentation and a brittle behavioral pin.
