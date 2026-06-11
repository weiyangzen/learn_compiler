# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-pcmpeq.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-pcmpeq.s`
Chain of `vpcmpeq*` self-compares that are treated as dependency-breaking. It verifies full parallelization at 2.00 IPC while still consuming normal vector resources, so it distinguishes “dependency-breaking” from “zero-uOp elimination.”
