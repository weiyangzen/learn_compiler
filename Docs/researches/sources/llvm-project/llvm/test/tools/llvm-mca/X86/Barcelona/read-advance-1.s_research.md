# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/read-advance-1.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/read-advance-1.s`
Demonstrates ReadAfterLd scheduling for folded-memory `mulps (%rdi), %xmm1`: the multiply can begin based on the loaded operand before the prior `addps` result is fully ready in the usual way. This guards the scheduler’s memory-operand decomposition logic.
