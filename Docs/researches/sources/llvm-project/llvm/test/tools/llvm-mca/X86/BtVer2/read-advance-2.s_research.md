# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-2.s`
Two `imull` instructions, the second with a memory operand, test implicit-read read-advance behavior. The visible claim is that the memory multiply can start at cycle 2 because load evaluation precedes the implicit register reads; this is narrow but important for implicit-operand instructions.
