# Research: sources/llvm-project/llvm/unittests/IR/PassBuilderCallbacksTest.cpp

Source group: `group-007250-a2196c622774`
Grouped report: `Docs/researches/groups/group-007250-a2196c622774_research.md`

## `sources/llvm-project/llvm/unittests/IR/PassBuilderCallbacksTest.cpp`
Purpose: exercises the new pass manager `PassBuilder` extension points: analysis registration, textual pipeline parsing, top-level pipeline parsing, and pass instrumentation callbacks across module/CGSCC/function/loop IR units.

Important symbols/configuration:
- `MockAnalysisHandleBase` and `MockPassHandleBase` are CRTP adapters that make gMock work with LLVM’s value-semantics pass/analysis managers.
- `MockPassHandle<T>` and `MockAnalysisHandle<T>` specialize run/invalidation signatures for `Module`, `LazyCallGraph::SCC`, `Function`, `Loop`, and `LoopNest`.
- `MockPassInstrumentationCallbacks` wraps `PassInstrumentationCallbacks` and exposes expectations for `runBeforePass`, `runBeforeSkippedPass`, `runAfterPass`, `runAfterPassInvalidated`, `runBeforeAnalysis`, `runAfterAnalysis`.
- `PassBuilderCallbacksTest<...>` fixture wires a synthetic IR module, registers mock analysis via `registerAnalysisRegistrationCallback`, and maps textual `"test-transform"` / `require<test-analysis>` / `invalidate<test-analysis>` via `registerPipelineParsingCallback`.

Dependencies:
- Heavy coupling to new PM APIs: `PassBuilder`, `PassManager`, `PassInstrumentation`, analysis managers, loop/CGSCC adaptors, `parseAnalysisUtilityPasses`.
- Uses `gtest/gmock` sequencing and regex-based name matching (`HasName`, `HasNameRegex`).

Integration role:
- Validates that external clients can inject passes/analyses through PassBuilder callbacks and that instrumentation observes the same scheduling/invalidation behavior users depend on.
- Covers skip behavior, invalidating passes, loop-nest extra-pass insertion, and custom top-level pipeline takeover.

Risks:
- Test expectations depend on pass naming strings and adaptor/pass-manager instrumentation order; internal renames or sequencing changes will break tests even if behavior is still acceptable.
- `ignoreNonMockPassInstrumentation()` intentionally masks unrelated builtins, so coverage is targeted rather than exhaustive.
- Loop tests rely on special-case extra pass insertion for `LoopNest`, which is easy to miss when changing loop pipeline behavior.

Study notes:
- Good reference for how LLVM textual pipeline parsing callbacks are expected to behave.
- The invalidation tests show the distinction between normal `runAfterPass` and `runAfterPassInvalidated` when a pass deletes/invalidates its IR unit.
