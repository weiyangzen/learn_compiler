# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/ResourcePressureView.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/ResourcePressureView.h`
- Purpose: declares the resource-pressure view and its sparse storage for per-resource cycle usage.
- Important symbols: `LastInstructionIdx`, `Resource2VecIndex`, `ResourceReleaseAtCycles`, `ResourceUsage`, `CommonResourceUsage`, and `NumResourceUnits`; public API is just constructor, `onEvent()`, `printView()`, and `toJSON()`.
- Dependencies: extends `InstructionView`; uses `DenseMap`, `MCInstPrinter`, `JSON`, and mca `ReleaseAtCycles`.
- Integration role: translates low-level issued-resource events into user-facing tables keyed by instruction order and resource-unit columns.
- Risks: only leaf-unit resources are represented; grouped resources are intentionally flattened away, so consumers must not expect one column per scheduling-model entry.
- Study notes: header comments clarify that printed values are average resource cycles consumed per instruction, not occupancy percentages.
