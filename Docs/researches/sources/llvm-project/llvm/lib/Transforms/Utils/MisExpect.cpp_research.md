# Research: sources/llvm-project/llvm/lib/Transforms/Utils/MisExpect.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/MisExpect.cpp`
Purpose: emits diagnostics/remarks when `llvm.expect`-driven branch expectations disagree with profile data.

Important symbols/configuration: `PGOWarnMisExpect` enables warnings; `MisExpectTolerance` and `LLVMContext` diagnostics settings control the acceptable miss window. `verifyMisExpect()` computes the “likely” branch from expected weights, scales it against real totals, applies tolerance, and calls `emitMisexpectDiagnostic()` if profiled behavior falls short.

Dependencies/integration: consumes `MD_prof` branch weights through `extractBranchWeights()`/`hasBranchWeightOrigin()` from `ProfDataUtils`, uses `BranchProbability` for threshold scaling, and emits both `DiagnosticInfoMisExpect` and `OptimizationRemark`.

Risks: assumes expected weights identify one max-weight target and compares only that index; switch source-location handling is approximate and may point at the condition producer rather than the switch site; backend mode relies on `!expected` origin metadata to avoid false positives with repeatedly rewritten weights.

Study notes: the frontend/backend split matches the file header’s profiling assumptions. This is a pure checker utility, not a transform.
