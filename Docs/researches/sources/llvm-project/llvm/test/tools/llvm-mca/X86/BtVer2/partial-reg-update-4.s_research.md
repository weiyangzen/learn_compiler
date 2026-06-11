# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-4.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-4.s`
`imulw %ax, %bx` followed by `lzcntw %ax, %bx` and `addw %cx, %bx` demonstrates a false dependency on `%bx` that prevents the `lzcnt` from overlapping with the multiply. The key risk area is rename logic for 16-bit defs, not instruction-table data.
