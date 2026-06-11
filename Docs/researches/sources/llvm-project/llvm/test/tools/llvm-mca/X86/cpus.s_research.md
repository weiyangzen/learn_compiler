# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/cpus.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/cpus.s`
Purpose: smoke test that a trivial `add %edi, %eax` runs across many X86 CPU models and exposes the expected summary numbers. Important configuration is `-resource-pressure=false -instruction-info=false`; the file is mainly a check that dispatch width and block throughput come from the selected sched model. Risk: broad backend fan-out makes this a common churn point for tuning.
