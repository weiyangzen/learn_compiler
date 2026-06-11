# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/direct-branch.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/direct-branch.s`
Purpose: minimal branch test for Exynos cores. Key config uses a single `b main` and checks identical dispatch width, near-zero latency, and very high IPC across M3/M4/M5. Dependencies/integration: validates branch instruction info and block throughput formatting, not detailed branch prediction behavior. Risks/study notes: this is mostly a sanity test that unconditional direct branches stay cheap and uniform across these models.
