# Research: sources/llvm-project/llvm/unittests/Analysis/LastRunTrackingAnalysisTest.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/LastRunTrackingAnalysisTest.cpp`
Purpose: tests `LastRunTrackingAnalysis`, which lets passes skip reruns when prior executions proved no changes are possible.

Important symbols/configuration:
- Fixture initializes full new-PM analysis manager stack and cross-registers proxies.
- `PassOption` models pass configuration compatibility; lower `Threshold` is considered compatible with a prior larger threshold.
- `ModuleNoopPass` uses `LastRunTrackingInfo::shouldSkip` and `update`, optionally with `PassOption`, and records execution in a bitmask.
- `PassA`/`PassB` are static IDs used to distinguish passes.

Dependencies:
- `llvm/Analysis/LastRunTrackingAnalysis.h`.
- New pass manager registration via `PassBuilder`.
- `OptionalPassInfoMixin` shows these passes may carry option metadata into last-run tracking.

Integration role:
- Verifies the cache/skip protocol for repeated passes inside a `ModulePassManager`.
- Confirms that module modification invalidates later skip assumptions across pass IDs/options.

Risks:
- The semantics of `isCompatibleWith` are encoded in test-local `PassOption`; real users must keep compatibility relations sound or skips become wrong.
- Bitmask-based expected execution order is dense but opaque without the comments.

Study notes:
- Preservation of `LastRunTrackingAnalysis` in `PreservedAnalyses` is essential; otherwise the optimization being tested would be invalidated away.
- The test is a compact spec for skip behavior: same pass/no intervening changes can skip, but stronger options or intervening mutations force rerun.
