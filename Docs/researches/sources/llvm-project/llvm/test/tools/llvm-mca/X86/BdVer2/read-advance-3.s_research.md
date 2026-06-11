# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/read-advance-3.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/read-advance-3.s`
Purpose: tests read-advance under `-dispatch=3` with `addq %rdi,%rsi`, then memory-form `addq (%rsp),%rsi`, then independent `addq %rdx,%r8`. The second add can start promptly due to the folded load, while the third is held back by dispatch/dependency ordering, making this both a read-advance and dispatch-policy regression. Risk: failures may come from either dispatch-width handling or dependency timing.
