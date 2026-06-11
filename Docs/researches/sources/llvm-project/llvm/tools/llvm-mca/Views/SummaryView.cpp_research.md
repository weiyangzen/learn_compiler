# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/SummaryView.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/SummaryView.cpp`
- Purpose: computes the high-level performance summary: iterations, total instructions, cycles, uOps/cycle, IPC, dispatch width, and block reciprocal throughput.
- Important symbols: constructor precomputes resource-mask mappings; `onEvent()` tracks last dispatched instruction index and, on retirement of iteration-0 instructions only, accumulates per-block micro-op count and per-resource cycle usage from `InstrDesc::Resources`; `collectData()` derives display values, including `computeBlockRThroughput()`.
- Dependencies: `MCSchedModel`, `MCInst`, `Instruction`, `InstrDesc`, `computeProcResourceMasks()`, `getResourceStateIndex()`, and `computeBlockRThroughput()`.
- Integration role: default llvm-mca overview view unless explicitly disabled.
- Risks: per-block resource/uop counts are learned only from first-iteration retire events; this is efficient, but correctness assumes the loop body is stable across iterations and fully retires. Division by `TotalCycles` is unchecked in `collectData()`.
- Study notes: `DispatchWidth` uses the CLI override when nonzero, otherwise model `IssueWidth`, so this summary reflects simulation overrides.
