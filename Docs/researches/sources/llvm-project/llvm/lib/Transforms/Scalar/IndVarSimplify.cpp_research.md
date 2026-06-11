# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/IndVarSimplify.cpp

Source group: `group-006674-a83a1ae2982a`
Grouped report: `Docs/researches/groups/group-006674-a83a1ae2982a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/IndVarSimplify.cpp`

- **Purpose:** Core loop canonicalization pass for induction variables. It rewrites non-integer IVs, simplifies IV users via `ScalarEvolution`, widens narrow IVs when profitable, replaces loop exit values, canonicalizes exit tests, predicates exits, and performs LFTR (`linearFunctionTestReplace`).
- **Important symbols/configuration:** `IndVarSimplify` owns `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `TargetLibraryInfo`, `TargetTransformInfo`, optional `MemorySSAUpdater`, and a `DeadInsts` cleanup list. Main tunables are `ReplaceExitValue`, `UsePostIncrementRanges`, `DisableLFTR`, `LoopPredication`, `LoopPredicationTraps`, and `AllowIVWidening`. `STATISTIC`s track widening, exit rewrites, LFTR rewrites, extend elimination, and IV elimination.
- **Key implementation pieces:**
  - Floating IV lowering: `maybeFloatingPointRecurrence()`, `tryConvertToIntegerIV()`, `canonicalizeToIntegerIV()`.
  - IV user simplification/widening: `simplifyAndExtend()` with `simplifyUsersOfIV()` and `createWideIV()`.
  - Exit handling: `canonicalizeExitCondition()`, `optimizeLoopExits()`, `predicateLoopExits()`, `rewriteFirstIterationLoopExitValues()`.
  - LFTR: `FindLoopCounter()`, `genLoopLimit()`, `linearFunctionTestReplace()`.
  - Cleanup: `sinkUnusedInvariants()`, dead-inst deletion, final `DeleteDeadPHIs()`.
- **Dependencies/integration:** Deeply coupled to LLVM loop canonical forms and analyses: requires recursive LCSSA and LoopSimplify form, uses `ScalarEvolution` aggressively, updates `MemorySSA` when present, and signals `ShouldRunExtraSimpleLoopUnswitch` when exit predication/simplification enables extra unswitching.
- **Risks/constraints:** Many transforms are gated by poison/undef safety (`hasConcreteDef`, `mustExecuteUBIfPoisonOnPathTo`), nowrap correctness, and SCEV invalidation. Floating-IV conversion is intentionally narrow. Several comments note duplicated reasoning to avoid SCEV caching worse forms.
- **Study notes:** Read `run()` first for phase order. The interesting tension is between getting better SCEV facts and avoiding early SCEV queries that freeze less precise results.
