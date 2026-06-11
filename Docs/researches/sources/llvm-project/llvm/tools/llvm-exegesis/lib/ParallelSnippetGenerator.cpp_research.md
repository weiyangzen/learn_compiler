# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/ParallelSnippetGenerator.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ParallelSnippetGenerator.cpp`
- Purpose: generates snippets meant to maximize parallel execution by avoiding def/use overlap and spreading memory accesses.
- Important symbols:
  - `instantiateMemoryOperands()` assigns scratch-memory offsets and duplicates instructions until at least `kMinNumDifferentAddresses`.
  - `RegRandomizationStrategy` controls register reuse patterns.
  - `generateSingleRegisterForInstrAvoidingDefUseOverlap()` and friends choose non-aliasing explicit registers while respecting implicit defs/uses and tied operands.
  - `generateCodeTemplates()` classifies self-aliasing cases and emits one or more `CodeTemplate`s with explanatory `Info`.
- Dependencies: `BenchmarkRunner::ScratchSpace`, `MCInstrDescView`, `Target`, LLVM random helpers.
- Integration role: main generator for uops/throughput-style measurements where dependencies should be minimized.
- Risks:
  - Heuristics are register-pressure-sensitive; failure to find a legal assignment returns an empty template set.
  - Memory duplication assumes max access size from the target is sufficient to avoid overlap.
- Study notes: tied operands force generation of multiple instruction instances; untied cases often stop after one.
