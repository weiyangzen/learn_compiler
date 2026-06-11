# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/aes.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/aes.s`
Purpose: checks Exynos M3/M4/M5 AES instruction cost models. Key instructions are `aese`, `aesmc`, `aesd`, `aesimc`; M3/M4 expect 1-cycle latency and ~2 IPC, while M5 expects 2-cycle latency and roughly half the IPC. Dependencies/integration: tied directly to the Exynos per-CPU scheduling models and printed instruction tables. Risks/study notes: the repeated cross-core comparison shows same ISA, different modeled crypto pipeline depth.
