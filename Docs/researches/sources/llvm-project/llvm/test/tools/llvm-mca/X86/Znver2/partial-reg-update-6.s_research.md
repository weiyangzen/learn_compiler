# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-6.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-6.s`
This file checks that false dependencies on `%ecx/%cx` affect execution ordering for two folded-load `lzcntw` instructions after `imull %edx,%ecx`, while the memory loads themselves may begin immediately. Important details are the mixed uOp counts (`imull` = 1, each load-folded `lzcntw` = 2), 5-cycle load-form latency, and resource usage spread across AGUs, ALUs, and the multiplier. It integrates register-hazard and load-folding behavior in one test; risk is maintenance complexity because both dependency semantics and memory scheduling must stay aligned.
