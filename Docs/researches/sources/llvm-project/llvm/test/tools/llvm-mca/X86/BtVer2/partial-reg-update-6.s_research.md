# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-6.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-6.s`
`imul %edx, %ecx` then two memory `lzcntw` writes to `%cx` combine load folding with partial-register hazards. The visible study point is that the loads can start immediately, but the writes still serialize on `%ecx/%cx`, separating memory readiness from rename readiness.
