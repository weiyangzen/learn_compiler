# Research: sources/llvm-project/llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp

Source group: `group-006695-f855aeac6683`
Grouped report: `Docs/researches/groups/group-006695-f855aeac6683_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp`

- Purpose: lower `ScalarEvolution` expressions into LLVM IR while trying to reuse existing instructions, preserve dominance/LCSSA, hoist cheap invariant work, and avoid introducing incorrect poison behavior.
- Major responsibilities:
  - Expand core SCEV forms: casts, add/mul/div, pointer arithmetic, add recurrences, min/max intrinsics, `vscale`, and SCEV predicates.
  - Reuse nearby instructions/casts where dominance and poison semantics permit (`ReuseOrCreateCast`, `InsertBinop`, `expandAddToGEP`, `FindValueInExprValueMap`).
  - Maintain cleanup/recovery state for inserted instructions and original poison flags (`PoisonFlags`, `SCEVExpanderCleaner`).
- Important symbols/configuration:
  - `SCEVCheapExpansionBudget` is the public cost-budget knob for “cheap expansion.”
  - `CanonicalMode`, `LSRMode`, `SafeUDivMode`, `PreserveLCSSA`, `PostIncLoops`, `IVIncInsertLoop`, `IVIncInsertPos` govern expansion strategy.
  - `InsertedValues`, `InsertedPostIncValues`, `InsertedExpressions`, `ReusedValues`, `OrigFlags`, `RelevantLoops` are the internal caches/state maps.
- Notable implementation areas:
  - Cast expansion:
    - `InsertNoopCastOfTo` canonicalizes noop casts and handles non-integral pointer `inttoptr` via `ptradd null, idx`.
    - `visitPtrToAddrExpr` can reuse either `ptrtoaddr` or `ptrtoint`.
  - Arithmetic expansion:
    - `InsertBinop` scans nearby instructions to reuse an identical op if poison flags are compatible.
    - `visitMulExpr` groups repeated operands and expands exponentiation by squaring.
    - `visitUDivExpr` converts power-of-two divisors to `lshr`; in safe mode it may `freeze` the divisor and guard it with `umax(...,1)`.
  - Pointer arithmetic:
    - `expandAddToGEP` prefers `ptradd`/GEP form over `ptrtoint` arithmetic for alias-analysis friendliness.
  - Add recurrence / IV handling:
    - `getAddRecExprPHILiterally`, `expandAddRecExprLiterally`, `visitAddRecExpr` build or reuse induction PHIs/increments.
    - Supports post-inc users, canonical IV rewriting, LCSSA-phi reuse, congruent IV elimination, and IV increment hoisting.
    - `replaceCongruentIVs`/`replaceCongruentIVInc` are cleanup utilities to fold isomorphic induction variables.
  - Safety/verification:
    - `isSafeToExpand` rejects non-provably-safe divisions and addrecs lacking required preheaders in relevant modes.
    - `generateOverflowCheck` / predicate expanders materialize runtime checks for SCEV predicates.
    - `fixupLCSSAFormFor` inserts temporary uses and calls `formLCSSAForInstructions` when expansion would otherwise violate LCSSA.
  - Cost modeling:
    - `isHighCostExpansionHelper` and `costAndCollectOperands` estimate expansion cost using `TargetTransformInfo`.
- Dependencies:
  - Heavy coupling to `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `TargetTransformInfo`, `InstructionSimplify`, `ValueTracking`, `LoopUtils`, IR pattern matchers, and many LLVM IR instruction classes.
- Risks / invariants:
  - Dominance is central; many helpers assert new/reused values dominate current insertion points.
  - Poison-flag preservation is delicate: reused/moved instructions may have flags dropped and selectively re-inferred.
  - Post-inc handling can require synthesizing extra increments if latch-produced values do not dominate all uses.
  - Several reuse heuristics are intentionally local scans; they improve code quality but are not globally canonical.
  - LCSSA preservation is opportunistic and relies on helper insertion/removal of temporary IR.
- Study notes:
  - This file is both an IR builder and a legality layer for SCEV expansion.
  - The most important reading threads are: cast reuse, pointer-vs-integer expansion, addrec/IV materialization, poison handling, and cost-based “cheap expansion” logic.
