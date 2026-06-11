# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-all-views.s

Source group: `group-007013-75a3c7db4660`
Grouped report: `Docs/researches/groups/group-007013-75a3c7db4660_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A55-all-views.s`
Purpose: end-to-end regression for `--all-views` on the same Cortex-A55 mixed loop used in `A55-all-stats.s`, adding timeline and wait-time views on top of the statistical tables.

Important symbols/configuration: `RUN` uses `--all-views --iterations=2`. Instruction stream and most summary tables match `A55-all-stats.s`, but this file also checks the full timeline and average wait-time report. The `str` shows a shorter `DE` execution window than the loads/MAC, matching its 1-cycle latency.

Dependencies/integration role: depends on the combined rendering path for every major `llvm-mca` view. It serves as a comprehensive snapshot that the instruction info, stats, resource pressure, timeline, and wait-time sections all remain mutually consistent for one representative A55 basic block.

Risks: the most formatting-sensitive of the A55 tests here because it validates many sections at once. Duplicating the same kernel as `A55-all-stats.s` means changes often require coordinated updates across both files.

Study notes: compare this file directly with `A55-all-stats.s` to separate “counter correctness” from “presentation correctness.” The shared kernel makes it easier to study how the same modeled execution is exposed through different reporting views.
