# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-5.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-5.s`
Minimal reproducer for a standalone partial-register stall: a single `lzcntw %ax,%bx` repeated 1500 times. The test relies on the timeline slope and average queue wait, not on multi-instruction interaction, to show that repeated partial writes to `%bx` self-chain in the Znver2 model despite 1-cycle latency and 0.25 throughput metadata. Its integration role is narrow but useful as a baseline hazard test; risk is interpretability, since the stall is explained mostly by comment plus timeline shape.
