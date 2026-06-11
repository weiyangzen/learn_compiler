# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/CGProfile.cpp

Source group: `group-006664-98b0fdf49222`
Grouped report: `Docs/researches/groups/group-006664-98b0fdf49222_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/CGProfile.cpp`
Purpose: builds module-level call graph profile metadata (`"CG Profile"`) by aggregating estimated call counts from block frequency info and indirect-call value profiling.

Important symbols/configuration:
- `runCGProfilePass()` accumulates counts in `MapVector<pair<Function*, Function*>, uint64_t>`.
- `UpdateCounts()` filters out zero counts, non-lowered calls per `TargetTransformInfo`, null callees, and `dllimport` callees, then saturating-adds counts.
- `addModuleFlags()` emits a module flag `"CG Profile"` whose value is a distinct MDTuple of `(caller, callee, count)` nodes.

Dependencies/integration role:
- Uses `BlockFrequencyAnalysis` to derive per-basic-block execution counts from existing profile data (`F.getEntryCount()` must exist).
- Uses `InstrProfSymtab` plus `getValueProfDataFromInst(..., IPVK_IndirectCallTarget, ...)` to turn indirect-call value profile targets into functions.
- Runs as a module pass but pulls per-function analyses from the `FunctionAnalysisManager`.

Risks:
- `CGProfilePass::run()` ignores the boolean return from `runCGProfilePass()` and always returns `PreservedAnalyses::all()`, even though module flags may be appended; that is a notable preservation/invalidity mismatch in the visible code.
- Indirect-call profiling silently degrades if `Symtab.create()` fails.
- Only functions with entry counts participate, so output quality depends entirely on prior profiling passes.

Study notes:
- This pass does not rewrite IR instructions; it materializes summarized metadata for downstream consumers such as ThinLTO or profile-guided optimizations.
- Direct calls use the containing block’s profile count; indirect calls use value-profile counts instead of block count.
