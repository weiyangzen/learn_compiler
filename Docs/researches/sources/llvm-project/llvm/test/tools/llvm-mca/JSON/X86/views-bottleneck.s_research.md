# Research: sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-bottleneck.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-bottleneck.s`
- Purpose: JSON bottleneck-analysis regression on Haswell with some views explicitly disabled.
- Important visible checks: `RUN` enables `--bottleneck-analysis` and disables resource-pressure/instruction-info views. The JSON must still include `BottleneckAnalysis`, `Instructions`, `SummaryView`, `SimulationParameters`, and `TargetInfo`. The checked bottleneck is pure resource pressure on `HWPort5`, with `PressureIncreaseCycles` and `ResourcePressureCycles` both `56`.
- Integration/risk/study notes: this validates view-selection behavior and the bottleneck JSON payload, including opaque numeric dependency-edge fields like `Type` and `ResourceOrRegID`. It is brittle to analyzer internals because cycle counts and edge encoding are backend-specific.
