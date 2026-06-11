# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/DispatchStatistics.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/DispatchStatistics.cpp`
- Purpose: collects dispatch-stage statistics: generic stall counts, dispatched micro-op totals, and a histogram of micro-ops dispatched per cycle.
- Important symbols: `onEvent(const HWStallEvent&)` counts only generic stall kinds; `onEvent(const HWInstructionEvent&)` increments `NumDispatched` only for `Dispatched` events using `HWInstructionDispatchedEvent::MicroOpcodes`; `printDispatchHistogram()` and `printDispatchStalls()` format human-readable summaries; `toJSON()` exports stall counters only.
- Dependencies: depends on event enums in `HWStallEvent` / `HWInstructionEvent` and `llvm::format` for rounded percentages.
- Integration role: optional hardware-stats view added by `llvm-mca.cpp` when `-dispatch-stats` or umbrella options are enabled.
- Risks: JSON omits the per-cycle dispatch histogram, so text and JSON outputs are not feature-equivalent.
- Study notes: `NumCycles` is incremented in the header’s `onCycleBegin()`, while histogram binning happens in `onCycleEnd()`, so cycle accounting assumes both callbacks are delivered consistently.
