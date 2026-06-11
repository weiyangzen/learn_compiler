# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rank.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rank.s`
Dependency-graph ranking test over eight integer adds with multiple shared producers and consumers. The main value is the nontrivial chain structure: `%eax` fans out into `%ecx/%edx/%ebx`, then `%edx` and `%ebx` feed later ops, so it is useful for studying queue buildup and critical-node ordering.
