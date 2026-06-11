# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/TimelineView.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/TimelineView.h`
- Purpose: declares the timeline view and documents the display semantics in detail.
- Important symbols: `TimelineViewEntry`, `WaitTimeEntry`, `UsedBuffer`, and `DisplayChar`; public API includes event hooks plus `printTimeline()` and `printAverageWaitTimes()`.
- Dependencies: extends `InstructionView`; uses `FormattedStream`, `JSON`, and raw MC interfaces.
- Integration role: pairs source instructions with simulation-state transitions across potentially multiple iterations.
- Risks: `CycleDispatched` uses signed `int` with `-1` as sentinel while the rest are unsigned, so callers must respect that asymmetry. `UsedBuffer` stores `<resourceID, BufferSizer>` with a typo in comment/name but consistent code usage.
- Study notes: the header is the best reference for interpreting the glyph timeline and the meaning of each wait-time metric.
