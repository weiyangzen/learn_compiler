# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-sbb-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-sbb-1.s`
Two `sbb reg, reg` instructions demonstrate that destination-value dependencies are broken but the EFLAGS chain still serializes execution. The test’s integration role is to keep llvm-mca from overestimating ILP for dependency-breaking idioms that still read/write flags.
