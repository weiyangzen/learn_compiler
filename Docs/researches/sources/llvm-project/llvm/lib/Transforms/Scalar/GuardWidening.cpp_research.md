# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/GuardWidening.cpp

Source group: `group-006673-4e9ce6764dbf`
Grouped report: `Docs/researches/groups/group-006673-4e9ce6764dbf_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/GuardWidening.cpp`
Implements guard widening for `llvm.experimental.guard` and optionally widenable-condition branches. The pass merges dominated runtime checks into dominating guards/branches by strengthening earlier conditions, exploiting the legal property that guards may fail more often if deoptimization preserves correctness.

Important symbols/configuration:
- `WidenBranchGuards` controls whether widenable-condition branches participate.
- Helpers: `getCondition`, `setCondition`, `eliminateGuard`, `findInsertionPointForWideCondition`.
- `GuardWideningImpl` owns the algorithm, parameterized by `DominatorTree`, optional `PostDominatorTree`, `LoopInfo`, `AssumptionCache`, optional `MemorySSAUpdater`, a domtree root, and a `BlockFilter`.
- Profitability enum `WideningScore` ranks candidates.
- Core routines: `eliminateInstrViaWidening`, `computeWideningScore`, `canBeHoistedTo`, `makeAvailableAt`, `mergeChecks`, `hoistChecks`, `freezeAndPush`, `parseRangeChecks`, `combineRangeChecks`.

Dependencies/integration:
- Uses guard/widenable-condition utilities from analysis and transform support headers.
- Works both as a function pass and a loop pass; the loop pass limits scope to loop blocks plus preheader.
- Optionally updates MemorySSA when removing guards.
- Preserves CFG analyses and MemorySSA when successful.

Risks/limitations:
- File comment explicitly says the pass is not production-tuned and has quadratic behavior in guard count.
- Profitability is heuristic and conservative around loops, sibling loops, hotter blocks, and hoisting legality.
- Hoisting requires speculative safety and no memory reads in hoisted instructions.
- Poison handling is nontrivial: `freezeAndPush` may insert `freeze` and drop poison-generating flags to keep widened conditions legal.
- Range-check combining is specialized to certain unsigned compare forms and non-negative length assumptions.

Study notes:
- The pass distinguishes “widening condition synthesis is as cheap as one check” from “legal but maybe not cheaper”; that drives score selection.
- Widenable branches need special insertion-point handling to avoid turning loop-invariant widenable conditions into loop-variant conditions.
- Range-check fusion is a notable sub-optimization: multiple `base + offset u< length` checks can collapse to endpoint checks under precise arithmetic conditions.
