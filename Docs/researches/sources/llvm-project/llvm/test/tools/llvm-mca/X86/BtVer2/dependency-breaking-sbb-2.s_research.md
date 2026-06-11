# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-sbb-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-sbb-2.s`
`imul %edx, %eax`, `add %edx, %edx`, `sbb %eax, %eax` separates register and flag dependencies. The visible study point is that `sbb` does not wait on `%eax` from `imul`, but it does wait on EFLAGS from `add`, so the file guards partial dependency-breaking semantics.
