# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/scheduler-queue-usage.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/scheduler-queue-usage.s`
Purpose: verifies scheduler statistics output for a trivial block with no scheduler resource usage. Key config is `-iterations=1 -scheduler-stats -resource-pressure=false -instruction-info=false`; the single `b main` should yield “No scheduler resources used.” Dependencies/integration: targets the reporting layer for queue-usage histograms rather than per-instruction modeling. Risks/study notes: because the block is one branch only, this is a pure output-format/special-case test.
