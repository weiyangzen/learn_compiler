# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/NumericalStabilitySanitizer.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/NumericalStabilitySanitizer.cpp`
- Purpose: module pass for Numerical Stability Sanitizer (`nsan`). It builds shadow FP computations in wider types, tracks shadow memory/argument/return channels, and inserts runtime checks on escapes such as loads, stores, calls, returns, inserts, and optionally `fcmp`.
- Important configuration: `-nsan-shadow-type-mapping` controls per-type widening (`float`/`double`/`long double` to `d/l/q/e`), with constructor-time validation for size bounds and monotonicity. Other hidden toggles gate load/store/return/fcmp checking and special handling for non-FP constant stores.
- Important symbols: `MappingConfig`, `ShadowTypeConfig*`, `ValueToShadowMap`, `CheckLoc`, `NsanMemOpFn`, and `NumericalStabilitySanitizer`. Runtime ABI names are hard-coded (`__nsan_*` getters/checkers/copy/set-unknown functions, TLS globals for arg/ret shadow transport) and explicitly documented as needing sync with compiler-rt.
- Dependencies/integration: relies on `TargetLibraryInfo` to recognize math/lib calls and widen them to LLVM intrinsics where possible; hooks module ctor/init with `getOrCreateSanitizerCtorAndInitFunctions`; instruments mem intrinsics, calls, returns, and CFG via IRBuilder/basic block splitting.
- Risks/limitations: explicit lack of scalable vector support; many `report_fatal_error`/`llvm_unreachable` paths for unsupported IR shapes; known intrinsic widening is table-driven and incomplete; comments note long-double/f128 precision compromises. Visible suspicious spots worth rechecking: array checking uses `CreateExtractElement` on array-typed values, and long-double `emitFCmpCheck` truncates `R` from `L`, which looks like a likely bug.
- Study notes: function processing is staged: create arg/phi shadows, DFS-create instruction shadows, propagate side effects/checks, then backfill phi incoming shadows. The load/store/call path shows the full shadow-memory protocol and is the core to understanding runtime coupling.
