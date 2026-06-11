# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/SchedulerStatistics.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/SchedulerStatistics.cpp`
- Purpose: gathers scheduler issue-width statistics and scheduler/buffer occupancy.
- Important symbols: constructor pulls `LQResourceID`/`SQResourceID` from extra processor info and sizes `Usage` for all proc resources; `onEvent()` counts issued micro-ops, special-cases load/store queue occupancy on dispatch/executed events, and relies on `MostRecentLoadDispatched` / `MostRecentStoreDispatched` to avoid double-counting per source index; `onReservedBuffers()` / `onReleasedBuffers()` maintain occupancy for all other buffered resources; `updateHistograms()` samples occupancy and bins issue width.
- Dependencies: `MCSubtargetInfo`, `MCSchedModel`, `MCExtraProcessorInfo`, mca event callbacks for reserved/released buffers, and formatted/colorized output.
- Integration role: optional stats view that reflects scheduler pressure and queue fullness during backend simulation.
- Risks: file comment explicitly documents a design coupling to LSUnit semantics: it assumes LQ/SQ slots are reserved at dispatch and released at execute. If LSUnit changes, this view can drift without compile-time failure.
- Study notes: color policy in `printSchedulerUsage()` highlights near-full average occupancy in yellow and maxed-out buffers in red.
