# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCGenScalarMASSEntries.cpp

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCGenScalarMASSEntries.cpp`
- Purpose: module pass that retargets eligible scalar math-library calls to PowerPC MASS entry points when fast-math makes that legal.
- Important symbols:
  - `PPCGenScalarMASSEntries` stores a `std::map<StringRef, StringRef> ScalarMASSFuncs` initialized from `ScalarFuncs.def`.
  - Safety checks:
    - `isCandidateSafeToLower`: requires `FPMathOperator` and approximate-function (`afn`) behavior.
    - `isFiniteCallSafe`: requires `nnan`, `ninf`, and `nsz`; appends `"_finite"` suffix when true.
  - `createScalarMASSCall`: swaps the callee via `Module::getOrInsertFunction`, preserving function type and attributes.
  - `runOnModule`: iterates declared functions, snapshots users first, and rewrites direct `CallInst` users.
- Dependencies/configuration:
  - Requires `TargetTransformInfoWrapperPass`; also checks `TargetPassConfig`/`skipModule`.
  - Relies on `llvm/Analysis/ScalarFuncs.def` for the source-name to MASS-name mapping list.
- Integration role:
  - Late IR-level library-call retargeting pass for PPC fast-math pipelines; does not change function bodies, only call targets/prototypes.
- Risks:
  - Only rewrites direct `CallInst` users of declarations; indirect references or other user kinds are ignored.
  - Comments note missing `no-errno`/`trapping-math` IR checks, so legality is broader in code than the ideal policy.
- Study notes:
  - The implementation is intentionally simple: it is a callsite relinker, not a semantic matcher.
  - The `_finite` suffix decision is orthogonal to the base MASS entry lookup.
