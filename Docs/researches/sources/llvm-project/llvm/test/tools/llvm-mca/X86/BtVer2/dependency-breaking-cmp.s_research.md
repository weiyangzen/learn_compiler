# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-cmp.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-cmp.s`
Two-instruction test showing `cmp %eax, %eax` does not need the old `%eax` value to set flags before `cmovae`. The expected near-2 IPC and 1-cycle latencies make this a dependency-breaking flags regression rather than a resource test.
