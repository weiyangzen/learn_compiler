# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-3.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-3.s`
Shows false dependency on `%dx`: `movw %ax,%dx` cannot fully overlap with prior `addw %cx,%dx`, limiting ILP before `xorw %bx,%dx`. Integration role is partial-register hazard modeling for apparently simple 16-bit moves.
