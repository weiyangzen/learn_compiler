# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/in-order-bottleneck-analysis.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/in-order-bottleneck-analysis.s`
Purpose: confirms bottleneck analysis is suppressed for an in-order core. Key config runs Cortex-A55 once with `--all-views` and once with `--bottleneck-analysis`, checking absence of “Throughput Bottlenecks” in the first case and a warning in the second. Dependencies/integration: exercises command-line gating logic rather than instruction modeling; the lone `add w2, w3, #1` is only a minimal input block. Risks/study notes: the important contract is the warning text for unsupported CPU class, not performance numbers.
