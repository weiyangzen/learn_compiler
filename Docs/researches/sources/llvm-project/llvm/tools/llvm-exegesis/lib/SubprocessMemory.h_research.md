# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SubprocessMemory.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SubprocessMemory.h`
- Purpose: declares the shared-memory helper object.
- Important symbols: `AuxiliaryMemoryOffset = 1`, `AuxiliaryMemorySize = 4096`, memory-setup methods, and RAII destructor.
- Dependencies: depends on `BenchmarkResult.h` for `MemoryValue`, plus platform `pid_t` handling.
- Integration role: API consumed by subprocess execution paths and target-specific memory-setup code.
- Study notes: comments document the protocol: auxiliary memory slot 0 stores the perf counter FD, later slots store memory-definition FDs.
