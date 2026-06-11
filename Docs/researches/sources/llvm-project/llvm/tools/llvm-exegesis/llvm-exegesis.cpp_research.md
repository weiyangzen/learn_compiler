# Research: sources/llvm-project/llvm/tools/llvm-exegesis/llvm-exegesis.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/llvm-exegesis.cpp`
- Purpose: main CLI driver for benchmark generation/execution and analysis modes.
- Important symbols/configuration: extensive `cl::opt`/`cl::list` definitions for opcode selection, repetition/aggregation modes, snippet files, subprocess execution, validation counters, analysis clustering, CPU binding, dump options, and perf-counter behavior; core flows are `benchmarkMain()`, `analysisMain()`, `getOpcodesOrDie()`, `generateSnippets()`, and `runBenchmarkConfigurations()`.
- Dependencies: almost every exegesis subsystem, LLVM MC/target init, YAML benchmark I/O, clustering/analysis, and optionally libpfm.
- Integration role: orchestrates target initialization, `LLVMState` creation, snippet generation or parsing, repetitor selection, benchmark execution, result aggregation, and post-hoc analysis.
- Risks: many option combinations are mutually constrained and validated late; subprocess mode rejects dummy counters; snippet-file path supports memory annotations only in subprocess mode; `pfm::pfmTerminate()` is called unconditionally at the end of `benchmarkMain()`.
- Study notes: opcode selection is exclusive among `--opcode-index`, `--opcode-name`, and `--snippets-file`; `AggregateMin` runs both duplicate and loop repetition modes and aggregates afterward.
