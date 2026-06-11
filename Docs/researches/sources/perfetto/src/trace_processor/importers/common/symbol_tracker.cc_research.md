# Research: sources/perfetto/src/trace_processor/importers/common/symbol_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/symbol_tracker.cc`
Implements deferred frame symbolization after all events are extracted. `OnEventsFullyExtracted` scans unnamed frames, trying DSO-backed symbolization first and falling back to kernel symbols; `TrySymbolizeFrame` adjusts PCs for load-bias mismatches and absolute-symbol DSOs, while `SymbolizeKernelFrame` resolves against kernel address ranges. Dependencies are `StackProfileMappingTable`, in-memory DSO/kallsyms maps, and storage string interning. Risks: symbolization quality depends entirely on prior population of `dsos_`/`kernel_symbols_`, and PC adjustment rules are subtle.
