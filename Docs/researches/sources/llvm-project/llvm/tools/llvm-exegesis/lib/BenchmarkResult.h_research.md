# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkResult.h

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkResult.h`
- Purpose: core data-model header for benchmark inputs/results, memory/register initialization, and measurement statistics.
- Important symbols: `BenchmarkPhaseSelectorE`, `BenchmarkFilter`; `MemoryValue`, `MemoryMapping`; `BenchmarkKey` with instructions, register initial values, memory setup, config, snippet address, loop register; `BenchmarkMeasure`; `Benchmark` with mode, CPU/triple metadata, measurement vector, assembled bytes, and YAML read/write APIs; `PerInstructionStats`.
- Dependencies/integration: foundational header used across exegesis assembly, execution, analysis, and YAML serialization.
- Risks/study notes: `Benchmark` is movable but non-copyable; some enums are multi-purpose workflow controls, so callers need consistent interpretation; measurement semantics distinguish per-instruction, per-snippet, and raw values.
