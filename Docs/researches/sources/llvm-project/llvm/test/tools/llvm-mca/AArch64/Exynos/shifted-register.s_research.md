# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/shifted-register.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/shifted-register.s`
Purpose: Exynos equivalent of shifted-register ALU validation. Important instructions cover `adds/sub/ands/orr/eor` with `lsl/lsr/asr` and varied shift amounts; M5 shows the best total throughput and slightly lower reciprocal throughput on some ops. Dependencies/integration: exercises ALU scheduling with folded shifts and output normalization. Risks/study notes: some logical forms (`ands`) are cheaper than others on M3/M4, so this file helps distinguish per-opclass differences beyond “shifted register” as a whole.
