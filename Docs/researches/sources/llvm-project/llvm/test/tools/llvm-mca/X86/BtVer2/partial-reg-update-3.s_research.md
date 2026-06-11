# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-3.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-3.s`
`addw %cx, %dx`, `movw %ax, %dx`, `xorw %bx, %dx` forms a tight false-dependency chain on `%dx`. It is intentionally simple and shows ILP collapsing to 1 IPC even though the operations are individually cheap.
