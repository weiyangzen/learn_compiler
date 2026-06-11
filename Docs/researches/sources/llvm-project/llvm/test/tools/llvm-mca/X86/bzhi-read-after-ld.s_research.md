# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/bzhi-read-after-ld.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/bzhi-read-after-ld.s`
Purpose: same style of dependency test as `bextr-read-after-ld.s`, but for `bzhil`. It verifies a stable 3-uOp total block across tested CPUs, with Intel latency `6` and Zen latency `5`, plus Zen2-specific throughput `0.33`. Risk: any retuning of BMI scheduling tables will force updates here.
