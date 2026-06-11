# Research: sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-custom-parameters.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-custom-parameters.s`
- Purpose: broad JSON regression for “all views” output plus custom queue parameters on Haswell.
- Important visible checks: `RUN` passes `-lqueue=12 -squeue=12`, `--timeline`, `--all-stats`, and `--all-views`; JSON must include `BottleneckAnalysis`, `DispatchStatistics`, `InstructionInfoView`, `ResourcePressureView`, `SummaryView`, `TimelineView`, and `SimulationParameters` carrying the queue values.
- Integration/risk/study notes: this is effectively a schema-and-plumbing test for many JSON views at once, plus `-o` file output parity. Like the other JSON instruction-table tests, `ResourcePressureView` includes an aggregate row after the four real instructions; the timeline fields (`CycleDispatched`, `CycleIssued`, `CycleExecuted`, `CycleRetired`) are also checked exactly, so scheduler or formatting changes will surface here quickly.
