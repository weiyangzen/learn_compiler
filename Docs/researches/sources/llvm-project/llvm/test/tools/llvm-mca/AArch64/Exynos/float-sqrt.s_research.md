# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-sqrt.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-sqrt.s`
Purpose: single-precision exact sqrt versus Newton-style sqrt construction with zero-case handling. Important symbols mirror the double version but with fewer refinement rounds; `fcsel` again drops from 5-cycle latency on M3/M4 to 2 on M5. Dependencies/integration: tests FP arithmetic plus compare/select on the single-precision path. Risks/study notes: useful to compare directly with `double-sqrt.s` to separate precision effects from algorithm shape.
