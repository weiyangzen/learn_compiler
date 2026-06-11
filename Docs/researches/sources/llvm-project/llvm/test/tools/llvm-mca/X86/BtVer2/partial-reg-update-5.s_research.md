# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-5.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-5.s`
Single looping `lzcntw %ax, %bx` with a comment explicitly calling out a partial-register stall. It exists to pin the fact that a nominally cheap instruction can still behave like a throughput-limited chain because of false dependencies on the wider destination register.
