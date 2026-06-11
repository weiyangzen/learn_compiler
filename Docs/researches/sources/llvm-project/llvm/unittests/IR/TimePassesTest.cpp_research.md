# Research: sources/llvm-project/llvm/unittests/IR/TimePassesTest.cpp

Source group: `group-007250-a2196c622774`
Grouped report: `Docs/researches/groups/group-007250-a2196c622774_research.md`

## `sources/llvm-project/llvm/unittests/IR/TimePassesTest.cpp`
Purpose: checks timing-report collection for both legacy and new pass-manager timing paths.

Important symbols/configuration:
- Legacy path defines dummy `ModulePass`es `Pass1` and `Pass2`, registers them with `INITIALIZE_PASS`, runs them under `legacy::PassManager`, toggles global `TimePassesIsEnabled`, and emits reports via `reportAndResetTimings`.
- New-PM path uses empty `OptionalPassInfoMixin` passes `MyPass1` / `MyPass2`, `PassInstrumentationCallbacks`, `PassInstrumentation`, and `TimePassesHandler`.
- `setOutStream()` redirects timing output into `raw_svector_ostream` for assertions.

Dependencies:
- `LegacyPassManager`, `PassTimingInfo`, `PassInstrumentation`, `PassRegistry`, raw stream utilities.

Integration role:
- Confirms report generation/reset semantics and that individual pass names appear in output after runs.
- Demonstrates that new-PM timing is driven entirely by instrumentation callbacks rather than actual pass execution here.

Risks:
- Assertions depend on textual report containing `"report"` and pass names; output-format changes could break tests.
- Global `TimePassesIsEnabled` requires cleanup; the test resets it manually to avoid cross-test contamination.

Study notes:
- The new-PM test “pretends” passes ran by calling `runBeforePass`/`runAfterPass` directly; useful for understanding how timing hooks are connected.
- This file covers reporting/reset behavior, not timing accuracy.
