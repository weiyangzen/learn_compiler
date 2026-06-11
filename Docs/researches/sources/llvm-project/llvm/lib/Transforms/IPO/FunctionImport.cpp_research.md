# Research: sources/llvm-project/llvm/lib/Transforms/IPO/FunctionImport.cpp

Source group: `group-006646-2f73ac999a57`
Grouped report: `Docs/researches/groups/group-006646-2f73ac999a57_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/FunctionImport.cpp`
Purpose: ThinLTO summary-driven cross-module import engine. It decides what functions, globals, and optional declarations to import, computes import/export sets across modules, updates dead/live summary state, and performs backend IR moving/linking.

Important symbols/configuration:
- `cl::opt` flags control policy and testing behavior: `ImportInstrLimit`, `ImportCutoff`, `ImportInstrFactor`, hot/cold/critical multipliers, `ImportDeclaration`, `WorkloadDefinitions`, `UseCtxProfile`, `CtxprofMoveRootsToOwnModule`, `EnableImportMetadata`, `ForceImportAll`.
- `FunctionImporter::ImportMapTy` stores `(source module, GUID, import kind)` with definition-over-declaration precedence.
- `selectCallee` and `qualifyCalleeCandidates` encode import legality and threshold-based selection; rejection reasons are tracked via `ImportFailureReason`.
- `GlobalsImporter` recursively imports referenced global vars when legal, including declaration fallback when `ImportDeclaration` is enabled.
- `ModuleImportsManager` is the main planner; `WorkloadImportsManager` overrides policy using JSON workload definitions or contextual profile roots.
- `ComputeCrossModuleImport`, `gatherImportedSummariesForModule`, `EmitImportsFiles`, and `processImportsFiles` support thin link planning and backend index materialization.
- `computeDeadSymbolsAndUpdateIndirectCalls` / `computeDeadSymbolsWithConstProp` mark live summaries, update indirect call GUIDs, and propagate attributes.
- `thinLTOFinalizeInModule` and `thinLTOInternalizeModule` apply summary-derived linkage/visibility/internalization after import.
- `FunctionImporter::importFunctions` lazily loads source modules, materializes selected globals, rewrites aliases as cloned aliasees, renames via `renameModuleForThinLTO`, and uses `IRMover` to link imports.

Dependencies:
- Heavy coupling to `ModuleSummaryIndex`, `FunctionSummary`, `GlobalVarSummary`, `ValueInfo`, `IRMover`, `renameModuleForThinLTO`, `internalizeModule`, `CloneFunction`, `PGOCtxProfileReader`, JSON parsing, and lazy bitcode/IR loading.
- Uses liveness, prevailing-copy, linkage, and profile hotness information from earlier ThinLTO analysis.

Integration role:
- Central IPO/ThinLTO bridge between summary analysis and backend module mutation.
- Thin link computes import/export plans; backend uses those plans to load modules and splice selected IR while preserving linkage semantics and summary consistency.

Risks:
- Many policy branches are flag-driven and test-only paths (`ImportAllIndex`, `ImportDeclaration`, workload JSON) can diverge from production assumptions.
- Local-linkage collision handling depends on module-path uniqueness and PGO naming conventions.
- Alias import is simplified by cloning aliasees; non-function or complex alias cases are intentionally limited.
- Dead-symbol and prevailing-copy logic is correctness-sensitive; mistakes can cause undefined references, missed internalization, or over-importing.
- Static `ImportCount` inside `computeImportForFunction` is process-global state, not obviously per-module scoped.

Study notes:
- Read in four passes: candidate qualification/selection, module-level planning, backend import execution, post-import finalization/internalization.
- The workload-aware manager is a separate policy layer; core import legality still comes from the same candidate filters.
- Debug/stat counters are extensive and useful for tracing import decisions and regressions.
