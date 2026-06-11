# Research: sources/llvm-project/llvm/lib/Transforms/Utils/BypassSlowDivision.cpp

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/BypassSlowDivision.cpp`
- Purpose: rewrites expensive integer `div`/`rem` into a fast-path using narrower unsigned division when operands are proven or tested to fit a smaller width.
- Important symbols: `FastDivInsertionTask`, `QuotRemPair`, `QuotRemWithBB`, `DivCacheTy`, `BypassWidthsTy`, `bypassSlowDivision`. Key methods are `getValueRange`, `isHashLikeValue`, `insertOperandRuntimeCheck`, and `insertFastDivAndRem`.
- Dependencies: uses `KnownBits`/`computeKnownBits` for range reasoning, `SplitBlock` and CFG utilities for control-flow insertion, plus optional `DomTreeUpdater` and `LoopInfo` maintenance when new blocks are created.
- Integration role: a localized CFG/IR peephole for targets where small-width division is materially cheaper. It caches quotient/remainder pairs per basic block so matching div/rem ops can share the transformed computation.
- Risks: the optimization assumes the fast path is only valid for non-negative values fitting `BypassType`; signed handling is conservative. CFG surgery must keep dominator and loop info in sync. The heuristic that treats XOR/multiply-by-large-constant/PHI chains as hash-like can skip profitable cases, but is designed to avoid unprofitable control flow.
- Study notes: there are three main modes: full in-place narrowing if both operands are known short, an unsigned-specialized path when only the dividend is known short, and a general two-block fast/slow split otherwise. Constant divisors are intentionally rejected in the control-flow case because later lowering may replace them with magic multiplies.
