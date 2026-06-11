# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp/chunk-b17bc1151d40-00001-of-00002_research.md` |
| 2 | 262144-365650 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp/chunk-b17bc1151d40-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b17bc1151d40-00001-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp`

**Purpose:** Implements a large portion of LLVM InstCombine’s integer comparison folding logic, especially `icmp` canonicalization and strength reduction. This chunk covers helper routines and many `InstCombinerImpl::foldICmp*` paths for constants, casts, arithmetic, bitwise ops, shifts, GEP/pointer comparisons, min/max, overflow idioms, and intrinsic comparisons.

**Important symbols/configuration:**
- `DEBUG_TYPE "instcombine"` and `STATISTIC(NumSel, ...)` provide pass diagnostics/statistics.
- `ProfcheckDisableMetadataFixes` gates whether transformed `select` instructions inherit metadata.
- Arithmetic helpers: `addWithOverflow()`, `subWithOverflow()`, `computeOverflow()`, `OptimizeOverflowCheck()`.
- Pointer/GEP folds: `foldCmpLoadFromIndexedGlobal()`, `foldGEPICmp()`, `transformToIndexedCompare()`, `canRewriteGEPAsOffset()`, `rewriteGEPAsOffset()`.
- Constant/binary folds: `foldICmpWithZero()`, `foldICmpWithConstant()`, `foldICmpBinOpWithConstant()`, and opcode-specific helpers for `add`, `sub`, `mul`, shifts, `and`, `or`, `xor`, `div`, `rem`.
- Cast folds: `foldICmpWithTrunc()`, `foldICmpWithZextOrSext()`, `foldICmpWithCastOp()`, `foldICmpBitCast()`.
- Intrinsic folds: handles `ctpop`, `ctlz`, `cttz`, `abs`, `bswap`, `bitreverse`, `fshl/fshr`, saturating arithmetic, `scmp/ucmp`, and overflow intrinsics.
- Pattern utilities include `isSignTest()`, `isMaskOrZero()`, `createLogicFromTable()`, `collectOffsetOp()`, and several local fold helpers.

**Dependencies:** This file relies heavily on LLVM IR and analysis APIs: `PatternMatch`, `APInt/APFloat`, `ConstantRange`, `KnownBits`, `DataLayout`, `InstructionSimplify`, `ConstantFolding`, `CmpInstAnalysis`, `CaptureTracking`, `VectorUtils`, intrinsic classes, and InstCombine’s internal builder/worklist/replacement utilities. Many transforms depend on target/layout information through `DL`, `TLI`, `SQ`, dominance conditions, and known bits/ranges.

**Integration role:** These routines are called by InstCombine’s comparison visitors, primarily to replace expensive or less canonical `icmp` forms with simpler predicates, constants, bit tests, range tests, intrinsic overflow checks, or comparisons on original operands. The code integrates with InstCombine’s mutation model via `replaceInstUsesWith()`, `eraseInstFromFunction()`, `addToWorklist()`, and `Builder` insertion points.

**Risks and correctness constraints:**
- Many folds depend on poison/undef, nowrap flags, `exact`, `inbounds`, one-use checks, signedness, vector element widths, address spaces, and scalable type exclusions.
- Pointer comparison folding is especially constrained: signed GEP compares are avoided, address-space casts and vector pointers are limited, and inbounds/null reasoning is carefully separated.
- Several transforms deliberately avoid increasing instruction count or register pressure using `hasOneUse()` and PHI-use checks.
- Constant-range rewrites must preserve signed/unsigned semantics and overflow behavior.
- Some comments flag TODO/FIXME areas: vector pointer support, non-splat vectors, refactoring duplicated simplify logic, and expanding overflow/saturating idiom handling.

**Study notes:**
- This chunk is a dense catalog of InstCombine idioms. A useful reading path is: zero/constant folds, binop-specific folds, cast folds, pointer/GEP folds, then intrinsic/overflow folds.
- The recurring pattern is: match a recognizable IR shape, prove semantic equivalence using flags/analysis, then emit a more canonical form.
- Pay close attention to when folds use `Cmp.isEquality()` versus relational predicates; many arithmetic identities are only valid for equality or only under `nuw/nsw/exact`.
- The file frequently prefers forms that expose later simplifications, such as replacing comparisons of masked/shifted values with range checks or comparisons against zero.
- The provided chunk ends mid-`processUMulZExtIdiom()`, so multiplication overflow idiom handling is only partially visible here.

### Chunk 2: `chunk-b17bc1151d40-00002-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCompares.cpp`

This chunk implements a large part of LLVM InstCombine’s compare folding logic for `icmp` and `fcmp`. Its purpose is to canonicalize comparisons, replace redundant compare idioms with simpler IR, and expose forms that later LLVM analyses/codegen understand better.

Important symbols and helpers visible here include:

- `processUMulZExtIdiom(...)`: recognizes widened `zext` multiply overflow checks and replaces them with `llvm.umul.with.overflow`.
- `getDemandedBitsLHSMask(...)`: computes which LHS bits matter for constant integer comparisons.
- `InstCombinerImpl::dominatesAllUses(...)` and `replacedSelectWithOperand(...)`: support select/cmp/branch rewrites guarded by dominance.
- `foldICmpUsingKnownBits(...)`: uses `KnownBits`, demanded bits, and range reasoning to fold or rewrite integer comparisons.
- `foldICmpUsingBoolRange(...)`, `canonicalizeICmpBool(...)`: simplify comparisons involving boolean-like values.
- `canonicalizeCmpWithConstant(...)`, `canonicalizeICmpPredicate(...)`: normalize predicates and constants.
- `foldVectorCmp(...)`: moves vector reverse/shuffle operations after comparisons when profitable.
- `foldICmpCommutative(...)`: handles commuted integer compare folds for GEPs, selects, min/max, abs, shifts, divisions, and masked values.
- `InstCombinerImpl::visitICmpInst(...)`: main integer-compare visitor coordinating the fold order.
- `foldFCmpIntToFPConst(...)`: rewrites FP comparisons of integer-to-FP conversions into integer comparisons when precision and range allow.
- `foldCmpSelectOfConstants(...)`: reduces compares of constant-valued selects into boolean logic tables.
- `foldFCmpReciprocalAndZero(...)`, `foldFCmpFpTrunc(...)`, `foldFabsWithFcmpZero(...)`, `foldSqrtWithFcmpZero(...)`, `foldFCmpFSubIntoFCmp(...)`: targeted floating-point compare simplifications.
- `InstCombinerImpl::visitFCmpInst(...)`: main floating-point compare visitor.

Dependencies are LLVM IR and analysis primitives: `ICmpInst`, `FCmpInst`, `CmpInst`, `Instruction`, `Value`, `Constant`, `APInt`, `APFloat`, `KnownBits`, `SimplifyQuery`, `DataLayout`, `DominatorTree`, `Intrinsic`, `IRBuilder`, `PatternMatch`, `SelectPatternResult`, and InstCombine helpers such as `replaceInstUsesWith`, `replaceOperand`, `foldOpIntoPhi`, `simplifyICmpInst`, and `simplifyFCmpInst`.

Integration role: this code is central to the InstCombine pass. `visitICmpInst()` and `visitFCmpInst()` are dispatch points invoked while simplifying LLVM IR compare instructions. The chunk shows careful sequencing: cheap canonicalization and InstSimplify happen early; min/max idioms are protected from destructive rewrites; more specialized folds happen later. Several transforms intentionally preserve or adjust flags such as `nuw`, `nsw`, `nnan`, `ninf`, and `samesign`.

Risks and correctness constraints are significant:

- Many folds depend on poison, undef, wrapping flags, exact FP semantics, denormal mode, NaN/infinity behavior, and dominance.
- Some transforms are deliberately blocked for vectors, non-legal integer widths, multi-use values, or non-one-use patterns.
- FP folds must preserve ordered/unordered predicate behavior around NaNs.
- Integer-to-FP folds are only valid when precision loss cannot affect the comparison.
- Select/min/max preservation avoids infinite combine loops and keeps idioms visible to ScalarEvolution and codegen.
- Replacing multiply overflow checks must preserve other uses of the original multiply via trunc/and rewrites.

Study notes: this file is a dense catalogue of LLVM compare canonicalization patterns. The safest way to study it is by following `visitICmpInst()` and `visitFCmpInst()` top-down, because fold ordering is part of correctness. Pay special attention to comments mentioning infinite loops, dominance, one-use checks, legal integer widths, and fast-math flags; those are usually the reason a seemingly obvious algebraic transform is conditional.
