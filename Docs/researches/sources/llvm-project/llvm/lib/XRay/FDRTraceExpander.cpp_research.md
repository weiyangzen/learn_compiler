# Research: sources/llvm-project/llvm/lib/XRay/FDRTraceExpander.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/FDRTraceExpander.cpp`
- Purpose: converts block-scoped FDR records into higher-level `XRayRecord` trace entries while maintaining thread/CPU/TSC state.
- Key symbols/config: `resetCurrentRecord()`, `BaseTSC`, `CPUId`, `PID`, `TID`, `IgnoringRecords`, `BuildingRecord`, and version-aware custom/typed event handling.
- Dependencies/integration: consumes verified/indexed FDR records and emits into a callback `C(...)`; used by `Trace.cpp`.
- Risks/study notes: correctness depends on TSC delta accumulation and buffer boundary semantics; `CallArgRecord` mutates the in-progress record, so ordering assumptions are strict.
