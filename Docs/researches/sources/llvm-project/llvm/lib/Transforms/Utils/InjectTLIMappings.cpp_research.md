# Research: sources/llvm-project/llvm/lib/Transforms/Utils/InjectTLIMappings.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/InjectTLIMappings.cpp`
- Purpose: injects VFABI vector-function mapping attributes/declarations onto calls using `TargetLibraryInfo` vectorization knowledge.
- Important symbols/configuration: stats counters `NumCallInjected`, `NumVFDeclAdded`, `NumCompUsedAdded`; helpers `addVariantDeclaration`, `addMappingsFromTLI`, `runImpl`; pass `InjectTLIMappings`.
- Dependencies: `TargetLibraryInfo`, `VectorUtils`/`VFABI` demangling and attribute setters, `ModuleUtils::appendToCompilerUsed`, instruction iteration, and attribute compatibility filtering.
- Integration role: enriches scalar library calls with vector variants so vectorizers can discover target/library-provided vector entry points.
- Risks/limits: only handles direct `CallInst` calls to known functions and skips `nobuiltin` or bitcasted-function cases; varargs are unsupported; vector declarations must have incompatible return/arg attributes stripped.
- Study notes: for each vectorization factor up to TLI’s widest fixed/scalable VF, and for predicated/unpredicated variants, the pass adds missing mangled mapping strings and synthesizes external vector declarations pinned via `@llvm.compiler.used`.
