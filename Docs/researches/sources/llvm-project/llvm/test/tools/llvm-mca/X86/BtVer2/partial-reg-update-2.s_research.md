# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-2.s`
`imulq %rax, %rbx`, `lzcntw %ax, %bx`, `addl %ecx, %ebx` is a false-dependency test around partial writes to `BX/EBX/RBX`. The timeline proves the later full-width add waits behind the partial-register chain, so this protects BtVer2 partial-register hazard modeling.
