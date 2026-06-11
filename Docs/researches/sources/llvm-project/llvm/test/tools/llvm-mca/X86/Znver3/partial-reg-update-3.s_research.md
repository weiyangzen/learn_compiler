# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-3.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-3.s`
- Purpose: regression for a false dependency on `%dx` across `addw`, `movw`, and `xorw`.
- Important symbols/configuration: single three-instruction loop body, `-iterations=1500`, `-timeline-max-iterations=6`.
- Dependencies: Znver3 partial-register semantics for 16-bit writes and `llvm-mca` scheduler/timeline reporting.
- Integration role: proves the `movw %ax,%dx` cannot overlap with the prior `addw %cx,%dx`, so the loop sustains only 1 IPC even though the theoretical block throughput is 1.5.
- Risks: move-elimination or overly aggressive rename assumptions could incorrectly let `movw` execute in parallel, hiding the false-dependence bug.
- Study notes: the steadily growing queue times across the six displayed iterations are the real signal; this is a loop-carried rename hazard test, not a latency microbenchmark.
