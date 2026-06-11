# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOForceFunctionAttrs.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOForceFunctionAttrs.cpp`
- Purpose: small module pass that force-applies size/optnone-style attributes to cold functions, based on explicit `cold` or profile-summary-derived coldness.
- Important symbols: `shouldRunOnFunction` and `PGOForceFunctionAttrsPass::run`. It respects existing `optnone`/`optsize` and reuses `ProfileSummaryInfo` plus `BlockFrequencyInfo`.
- Configuration/integration: behavior is driven by `ColdType` (`Default`, `OptSize`, `MinSize`, `OptNone`) from `PGOOptions::ColdFuncOpt`. `OptNone` also adds `NoInline`, but skips functions already marked `AlwaysInline`.
- Risks/study notes: deliberately narrow pass; it does not compute coldness itself, it trusts upstream profile summary and call-graph coldness. The main subtlety is attribute conflict handling, especially `AlwaysInline` vs `OptimizeNone`.
