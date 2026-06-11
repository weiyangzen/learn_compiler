# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyIndVar.cpp

Source group: `group-006696-59cd6e3be45c`
Grouped report: `Docs/researches/groups/group-006696-59cd6e3be45c_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SimplifyIndVar.cpp`
- **Purpose:** Implements loop induction-variable cleanup and widening utilities used by other LLVM loop passes. It does not define a pass; it exposes helpers like `simplifyUsersOfIV`, `simplifyLoopIVs`, and `createWideIV`.
- **Core pieces:** `SimplifyIndvar` handles local IV-user simplifications; `WidenIV` rewrites narrow integer IVs to a wider type and propagates the widened def-use chain. File-level `STATISTIC`s track transforms such as identity elimination, compare removal, remainder/division canonicalization, and widening effects.
- **Key simplifications in `SimplifyIndvar`:**
  - `foldIVUser` folds IV increments through `udiv`/`lshr` when SCEV proves equivalence, and drops `exact` when the fold invalidates it.
  - `eliminateIVComparison` uses `ScalarEvolution::evaluatePredicateAt` / `getLoopInvariantPredicate` to replace compares with constants, hoist invariant compares to the preheader, or mark compares `samesign` and canonicalize to unsigned predicates.
  - `simplifyIVRemainder`, `eliminateSDiv`, `replaceSRemWithURem` convert/removes `rem`/`sdiv` when non-negativity or range facts are known.
  - `eliminateOverflowIntrinsic`, `eliminateSaturatingIntrinsic`, `eliminateTrunc`, `replaceFloatIVWithIntegerIV`, and `replaceIVUserWithLoopInvariant` remove redundant overflow checks, saturating ops, trunc-based compares, FP round-trips, and loop-invariant IV-derived expressions.
  - `strengthenOverflowingOperation` and `strengthenRightShift` add `nuw`/`nsw`/`exact` flags from SCEV proofs rather than changing semantics.
- **Widening path:** `WidenIV` creates a new wide phi via `SCEVExpander`, tracks extension kind (`Zero`/`Sign`) in `ExtendKindMap`, reuses a widened increment when possible, and rewrites users by:
  - eliminating matching `sext`/`zext`,
  - cloning arithmetic/bitwise users if their widened SCEV stays an `AddRec`,
  - widening loop compares directly,
  - falling back to inserting truncs to isolate the old narrow IV.
- **Important supporting logic:** `getInsertPointForUses`, `findCommonDominator`, and post-increment range tracking (`calculatePostIncRanges`) are there to preserve dominance/LCSSA and recover non-negativity from control-dependent conditions and `experimental_guard`.
- **Dependencies:** Heavy on `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `SCEVExpander`, `TargetTransformInfo`, `ValueTracking`, `LoopUtils`, and IR pattern matching. The code is tightly coupled to SCEV’s notion of recurrences, range info, poison semantics, and safe code expansion.
- **Integration role:** This is a utility layer for IndVarSimplify and other loop optimizations that preserve SCEV. It improves downstream canonicalization, unswitching (`RunUnswitching`), strength reduction, and dead-code cleanup by producing simpler IV users and wider canonical IVs.
- **Risks / subtle points:**
  - Correctness depends on dominance, LCSSA preservation, and poison handling (`impliesPoison`, dropping poison-generating annotations/flags).
  - Many rewrites are intentionally gated by `isSafeToExpandAt`, expansion cost, and exact nowrap/signedness proofs; weakening those checks would risk code growth or semantic changes.
  - `WidenIV` explicitly avoids some aggressive `forgetValue()` propagation because of compile-time pathologies.
  - Several transforms reason in loop scope (`getSCEVAtScope`) and common-dominator contexts; using the wrong scope would misprove predicates.
- **Study notes:** Read top-down in three phases: `simplifyUsers()` worklist, exported entry points, then `WidenIV`. Pay special attention to where SCEV equality is treated as insufficient without dominance/poison checks; that is the main correctness theme of the file.
