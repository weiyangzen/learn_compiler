# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-3.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-3.s`
Adds an explicit integer producer (`add %eax, %eax`) before two `vpinsrb` consumers. It checks that the insert instructions keep their 2-uOp/7-cycle cost while the overall block settles near 1 IPC, so this is a dependency-plus-forwarding integration test rather than a bare instruction-table check.
