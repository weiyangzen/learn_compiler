# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegularizer.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegularizer.cpp`
- Purpose: regularizes LLVM IR before deeper SPIR-V lowering by eliminating constant expressions and rewriting problematic `i1` comparisons into logical operations.
- Important symbols: `runLowerConstExpr`, `runLowerI1Comparisons`, `runImpl`, and the legacy/new PM pass wrappers.
- Dependencies: LLVM IR builders, instruction iteration, constant APIs, and standard pass manager support.
- Integration role: prepares LLVM IR for the SPIR-V backend’s restrictions, especially the lack of constant-expression support and boolean operation constraints.
- Risks: constant-expression lowering inserts instructions into entry blocks or before users and assumes function-local replacement only; comments note no CSE cleanup is done. The pass always returns modified/preserved-none behavior via `runImpl(F)`.
- Study notes: the `i1` comparison lowering only targets a subset of predicates (`UGT`..`SLE`) and rewrites them with boolean algebra, which is a backend legality workaround rather than an optimization.
