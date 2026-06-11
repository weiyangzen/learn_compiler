# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/load.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/load.s`
Purpose: baseline integer load test for common scalar addressing modes and pair loads. Important symbols are literal `ldr`, `ldur`, post/pre-index byte/half loads, register/extended-register offsets, `ldnp`, `ldp`, and `ldpsw`; only M3 assigns extra uOps to the `wzr` extended-offset forms. Dependencies/integration: validates generic integer load modeling and addressing-mode folding. Risks/study notes: helpful contrast against `float-load.s`; many scalar integer loads stay cheaper and more uniform.
