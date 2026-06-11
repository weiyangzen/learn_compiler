# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkRunner.h

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkRunner.h`
- Purpose: declares the abstract benchmark runner API shared by latency/uops-style runners.
- Important symbols:
  - `ExecutionModeE { InProcess, SubProcess }` selects JIT execution backend.
  - `RunnableConfiguration` packages `BenchmarkResult` plus assembled `ObjectFile`.
  - `ScratchSpace` provides 1 MiB aligned memory for snippets touching memory.
  - `FunctionExecutor` abstracts “run snippet while sampling counters”.
  - Pure virtual `runMeasurements()` is the metric-specific extension point.
- Dependencies: `Assembler`, `BenchmarkCode`, `BenchmarkResult`, `LlvmState`, `SnippetRepetitor`, LLVM object/error types.
- Integration role: subclasses fill in only measurement aggregation logic while this base owns assembly/execution orchestration.
- Risks: move-only `RunnableConfiguration` intentionally prevents casual copying; callers must respect one-shot ownership semantics.
