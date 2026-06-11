# Research: sources/llvm-project/llvm/test/tools/llvm-mca/reservation-station-scale-factor.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/reservation-station-scale-factor.s`
Purpose: tests `-sched-model-reservation-station-scale-factor` for scaling reservation-station buffer sizes in debug output. Important symbols/configuration: multiple RUN lines cover upscale/downscale, fractional truncation, ignored nonpositive values, and special cases `BufferSize=-1/0/1`; uses Apple M1, Cortex-A53, and Exynos-M5. Dependencies/integration: validates CLI-driven transformation of scheduling-model resource metadata before simulation/debug printing. Risks/study notes: this is essentially a spec test for scaling semantics; the visible checks document invariants such as “truncate toward zero” and “fallback to original if scaled result <= 1”.
