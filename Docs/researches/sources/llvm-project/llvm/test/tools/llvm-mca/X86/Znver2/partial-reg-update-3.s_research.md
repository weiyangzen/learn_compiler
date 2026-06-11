# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-3.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-3.s`
Purpose: validate that a false dependency on `%dx` limits ILP across `addw`, `movw`, and `xorw`, so `movw %ax,%dx` does not overlap freely with the prior `addw %cx,%dx`. The long 1500-iteration run checks steady-state behavior, throughput (`0.8` block RThroughput), ALU resource spreading across `Zn2ALU0-3`, and queue growth in the timeline. This integrates as a throughput-level partial-register hazard test; risk is that the intended “false dependency” is documented only in comments and inferred from exact scheduling output.
