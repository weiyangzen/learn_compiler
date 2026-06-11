# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/DispatchStatistics.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/DispatchStatistics.h`
- Purpose: declares a lightweight `View` for dispatch pressure/stall statistics.
- Important symbols: `HWStalls` is sized to `HWStallEvent::LastGenericEvent`; `DispatchGroupSizePerCycle` is a `std::map<unsigned, unsigned>` histogram; `updateHistograms()` bins the current cycle then resets `NumDispatched`.
- Dependencies: `llvm/MCA/View.h` for the event interface, `SmallVector` for stall counters, and `<map>` for stable ordered histogram output.
- Integration role: plugged into the normal out-of-order simulation pipeline; its `printView()` emits stalls first, then the dispatch histogram.
- Risks: only “generic” stall events are stored; any target-specific/custom stall categories outside that range are ignored by design.
- Study notes: constructor zero-initializes counters and allocates the stall vector to enum size, so adding new generic stall kinds upstream changes the storage contract here automatically.
