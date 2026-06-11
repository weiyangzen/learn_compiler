# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCasts.cpp

Source group: `group-006657-234827d9e1d7`
Grouped report: `Docs/researches/groups/group-006657-234827d9e1d7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineCasts.cpp`
Purpose: implements InstCombine’s cast-specific simplifications for integer, floating-point, pointer, vector, and address-space casts. The file is a central legality/profitability layer for eliminating redundant casts, sinking/hoisting casts through producers, narrowing/widening expression trees, and canonicalizing patterns into forms that later LLVM analyses/codegen understand better.

Important symbols/configuration:
`EvaluateInDifferentTypeImpl` and `InstCombinerImpl::EvaluateInDifferentType` rebuild an expression tree in another type, supporting a limited opcode set and memoizing multi-use values via `EvaluatedMap`.
`InstCombinerImpl::commonCastTransforms` is the shared entry point for all cast visitors: constant simplification, eliminable cast-pair collapse, folding casts into `select`/`phi`, and moving casts across unary shuffles.
`TypeEvaluationHelper` drives legality checks for tree-wide type rewriting:
`canEvaluateTruncated`, `canEvaluateZExtd`, `canEvaluateSExtd` plus recursive helpers.
It tracks `Visited` and `Pending` so multi-user subgraphs are only rewritten when all relevant users were traversed.
Per-cast visitors contain most pattern logic: `visitTrunc`, `visitZExt`, `visitSExt`, `visitFPTrunc`, `visitFPExt`, `visitFPToUI`, `visitFPToSI`, `visitUIToFP`, `visitSIToFP`, `visitIntToPtr`, `visitPtrToInt`, `visitPtrToAddr`, `visitBitCast`, `visitAddrSpaceCast`.
Notable helpers include `narrowFunnelShift`, `narrowBinOp`, `foldVecTruncToExtElt`, `foldVecExtTruncToExtElt`, `transformZExtICmp`, `transformSExtICmp`, `optimizeVectorResizeWithIntegerBitCasts`, `optimizeIntegerToVectorInsertions`, `optimizeBitCastFromPhi`, and floating-point shrink helpers such as `getMinimumFPType`.

Dependencies:
Relies heavily on LLVM IR and analysis utilities: `PatternMatch`, `KnownBits`, `ConstantFolding`, `DataLayout`, `DebugInfo`, `APInt`, and `InstCombineInternal`.
Many transforms depend on target/layout facts:
pointer size and index type via `DataLayout`,
endianness for vector/int bitcast reshaping,
`shouldChangeType()` for legality/profitability,
`ComputeNumSignBits`, `MaskedValueIsZero`, `computeKnownBits`, `computeKnownFPClass`.
Intrinsic-aware code handles `vscale`, funnel shifts (`fshl`/`fshr`), saturating arithmetic, compare intrinsics (`scmp`/`ucmp`), math intrinsics, `ptrmask`, `ctlz`, `bswap`, and `bitreverse`.

Integration role:
This file is one of the main InstCombine normalization layers. It converts IR into simpler/canonical forms that unlock later combines, demanded-bits reasoning, vectorization, and backend lowering. Several transforms explicitly prefer patterns that backends recognize better, such as `extractelement`, `shuffle`, integer masks instead of cast pairs, or vector bitcasts before bitwise logic. Debug info preservation is handled in some cast-collapsing paths with `replaceAllDbgUsesWith`.

Risks:
Many folds are constrained by poison/UB behavior; comments explicitly avoid using later context in some div/rem cases to avoid introducing traps.
Multi-use graph rewriting is subtle; `Pending`/`Visited` prevents unsafe duplication, but this area is easy to regress.
Pointer/integer folds are target-sensitive; wrong pointer-width or endianness handling would miscompile.
FP narrowing is numerically delicate and guarded by mantissa-width proofs; changes here need careful validation against double-rounding and exact-conversion assumptions.
Some transforms are intentionally limited to avoid backend legality issues, especially scalar/vector and unusual-type bitcasts.

Study notes:
Read `commonCastTransforms` first; it establishes the generic cast-combine framework used by nearly every visitor.
Then study `TypeEvaluationHelper` and `EvaluateInDifferentTypeImpl` together; they form the core “rewrite whole tree in a different type” mechanism.
`visitTrunc`, `visitZExt`, and `visitSExt` are the densest and most representative sections for integer cast reasoning.
`visitBitCast` is the main vector/endianness/canonicalization hub and contains several backend-motivated transforms.
Watch comments for profitability boundaries: many folds are legal but deliberately skipped when they would duplicate work, create illegal types, or fight backend lowering.
