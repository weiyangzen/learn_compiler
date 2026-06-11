# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-cmpxchg.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-cmpxchg.s`
Purpose: Znver4 regression for `cmpxchg8b`/`cmpxchg16b`, with and without `lock`. Important expectations: these are huge multi-uOp operations (`15` and `26` uOps respectively), marked as both load and store, but the locked forms are modeled identically to the unlocked forms in this table. Resource pressure is concentrated entirely on ALU ports, not AGUs/LSU in the checked breakdown. Integration role: protects complex atomic/RMW scheduling entries that are easy to get wrong. Risk/study note: the identical locked/unlocked expectations are noteworthy and should be revisited if the underlying scheduler starts modeling lock effects differently.
