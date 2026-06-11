# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/Target.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Target.cpp`
- Purpose: implements target registry, generic target defaults, perf-counter selection, and default generator/runner factories.
- Important symbols: global `cl::OptionCategory` objects, `ExegesisTarget::lookup/registerTarget`, `getIgnoredOpcodeReasonOrNull`, `createCounter`, `createSnippetGenerator`, `createBenchmarkRunner`, `getPfmCounters`, and `getDefault`.
- Dependencies: depends on benchmark runners, snippet generators, `PerfHelper`, and LLVM target/triple utilities.
- Integration role: hub layer between `LLVMState` and concrete architecture backends; it decides which generator/runner to instantiate for each benchmark mode.
- Risks: unsupported or missing perf-counter definitions become hard user-facing errors in measure phase; registry is explicitly not thread-safe.
- Study notes: `PfmCountersInfo::Default` and `Dummy` are constexpr-like static PODs, and lookup uses a sorted CPU table with optional empty-string default entry.
