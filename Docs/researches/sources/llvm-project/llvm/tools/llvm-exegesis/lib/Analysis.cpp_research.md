# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Analysis.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Analysis.cpp`
- Purpose: renders exegesis benchmark clustering results as CSV or HTML and compares measured clusters against LLVM scheduling-model expectations.
- Important symbols: escaping helpers for CSV/HTML; `writeSnippet()` disassembles encoded snippets via `DisassemblerHelper`; `printInstructionRowCsv()` emits cluster rows; `makePointsPerSchedClass()` groups benchmarks by resolved sched class; `SchedClassCluster::measurementsMatch()` compares cluster centroids to `ResolvedSchedClass`; HTML printers render cluster tables, sched-class metadata, and raw noise clusters.
- Dependencies/integration: uses `BenchmarkResult`, `Clustering`, `SchedClassResolution`, `LLVMState`, `MCSubtargetInfo`, and disassembly helpers; implements `Analysis::run<PrintClusters>` and `run<PrintSchedClassInconsistencies>`.
- Risks/study notes: sched-class grouping uses only the key instruction’s class, not full snippets; HTML output is hand-built and not templated; empty/undecodable snippets degrade into explicit error markers.
