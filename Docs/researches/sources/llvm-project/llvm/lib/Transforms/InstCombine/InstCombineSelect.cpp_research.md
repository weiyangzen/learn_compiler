# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineSelect.cpp

Source group: `group-006660-1874ecdf68fc`
Grouped report: `Docs/researches/groups/group-006660-1874ecdf68fc_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineSelect.cpp`

Implements LLVM InstCombine’s `select` canonicalization/folding logic, centered on `InstCombinerImpl::visitSelectInst(SelectInst &SI)`. The file is a large pattern-rewrite engine for `select` over integer, floating-point, vector, compare, overflow, intrinsic, and CFG-adjacent forms. Its purpose is to replace branchless IR idioms with cheaper/canonical equivalents while preserving poison/UB semantics.

Important symbols and structure:
- `visitSelectInst` is the main dispatcher. It first tries generic simplification (`simplifySelectInst`), then a long sequence of specialized folds and canonicalizations.
- Core helpers include:
  - Compare-driven rewrites: `foldSelectInstWithICmp`, `foldSelectICmpMinMax`, `foldSelectICmpEq`, `foldSelectValueEquivalence`, `foldSelectEqualityTest`, `foldSelectToCmp`, `foldSelectWithExtremeEqCond`.
  - Binop/intrinsic sinking/hoisting: `foldSelectOpOp`, `foldSelectIntrinsic`, `foldSelectIntoOp`, `foldSelectBinOpIdentity`, `foldSelectWithConstOpToBinOp`.
  - Saturation/abs/sign idioms: `canonicalizeSaturatedAdd*`, `canonicalizeSaturatedSubtract*`, `foldAbsDiff`, `foldBitCeil`, sign-function rewrite to `llvm.scmp`.
  - FP-specific rewrites: `foldSelectWithFCmpToFabs`, `foldSelectToCopysign`, `foldSelectIntoAddConstant`, `foldSelectOfOrderedFAbsCmpOfNaNScrubbedValue`.
  - Bit-test / masking patterns: `foldSelectICmpAnd`, `foldSelectICmpAndBinOp`, `foldSetClearBits`, `foldRoundUpIntegerWithPow2Alignment`, `foldSelectNegNot`.
  - Vector/cfg rewrites: `canonicalizeSelectToShuffle`, `canonicalizeScalarSelectOfVecs`, `foldVectorSelect`, `foldSelectToPhi`.
- Utility routines like `replaceInInstruction`, `simplifyNestedSelectsUsingImpliedCond`, `impliesPoisonOrCond`, and `hasAffectedValue` support local speculative substitution and poison-aware simplification.

Dependencies and configuration:
- Heavy use of LLVM pattern matchers from `llvm/IR/PatternMatch.h` (`match`, `m_ICmp`, `m_Select`, `m_FAbs`, etc.).
- Relies on `InstCombineInternal.h`, `InstCombinerImpl`, `IRBuilder`, `InstructionSimplify`, `ValueTracking`, `CmpInstAnalysis`, `OverflowInstAnalysis`, `VectorUtils`, `KnownBits`, `ConstantRange`, `AssumptionCache`, and `DominatorTree`.
- Uses LLVM intrinsics extensively as canonical targets: `abs`, `smin/smax/umin/umax`, `uadd_sat/usub_sat/sadd_sat/ssub_sat`, `cttz/ctlz/ctpop`, `fshl/fshr`, `copysign`, `ldexp`, `vector_reverse`.
- `ProfcheckDisableMetadataFixes` gates whether branch/profile metadata is adjusted during select rewrites.
- FP behavior is conditioned by `FastMathFlags`, `DenormalMode`, and helpers like `cannotBeNegativeZero`, `computeKnownFPClass`, `canIgnoreSignBitOfZero/NaN`.

Integration role:
- This is one of InstCombine’s canonicalization hubs: many later passes and target lowers benefit when `select` trees are rewritten into min/max intrinsics, saturating arithmetic intrinsics, compares, shuffles, PHIs, funnel shifts, or simpler binops.
- It bridges scalar IR simplification, vector canonicalization, and poison-aware legality. Several transforms are explicitly designed to enable later folds rather than reduce instruction count immediately.
- The file cooperates with the InstCombine worklist by mutating flags/operands and re-enqueuing affected instructions (`addToWorklist`, `Worklist.push/add`).

Key correctness constraints and risks visible in the code:
- Poison/UB handling is a dominant concern. Many transforms explicitly bail out or insert `freeze` when moving operations across a `select` could expose poison or immediate UB, especially for `div/rem`, overflow flags, `cmpxchg`, and FP zero/sign behavior.
- FP transforms are carefully gated on `nnan`, `ninf`, `nsz`, denormal mode, and signed-zero reasoning. Several comments note that seemingly obvious folds are invalid without those guarantees.
- Many transforms depend on one-use conditions for profitability and to avoid undo/redo loops with other InstCombine folds.
- Some rewrites intentionally drop poison-generating annotations or nowrap flags because guarded poison may become exposed after sinking/hoisting.
- Vector rewrites avoid lane-crossing unsafety and reject undef/poison-sensitive shuffle masks.
- The file contains many canonicalization choices specifically to prevent infinite transform cycles.

Study notes:
- Read `visitSelectInst` top-down as a priority-ordered rewrite pipeline; transform ordering matters.
- The most recurring themes are:
  - turn `select(cmp, X, Y)` into intrinsic/cmp/binop normal forms;
  - exploit equivalence implied by equality compares;
  - preserve semantics around poison, undef, signed zero, and overflow flags.
- Good entry points for understanding style are `foldSelectOpOp`, `foldSelectValueEquivalence`, `foldSelectWithFCmpToFabs`, and `foldSelectInstWithICmp`; they show the common pattern of structural match, legality checks, and builder-based reconstruction.
- The file is effectively a catalog of canonical IR idioms for branchless arithmetic, bit tests, min/max, saturating math, and vector selection.
