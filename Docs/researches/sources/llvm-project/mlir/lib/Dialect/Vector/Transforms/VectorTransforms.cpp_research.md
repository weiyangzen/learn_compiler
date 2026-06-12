# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorTransforms.cpp

## Purpose
This file collects rewrite-pattern population utilities for canonicalizing and decomposing MLIR Vector dialect operations. Its scope is intra-vector cleanup: folding vector reductions into contracts or outer products, combining transpose/broadcast operations with contractions, sinking elementwise and memory operations through vector extracts/stores, materializing masks, dropping unit dimensions, and breaking larger vector bitcasts/reductions into simpler pieces.

## Important APIs/data structures
- Public pattern entry points include `populateFoldArithExtensionPatterns`, `populateVectorMaskMaterializationPatterns`, `populateDropUnitDimWithShapeCastPatterns`, `populateBubbleVectorBitCastOpPatterns`, `populateBreakDownVectorBitCastOpPatterns`, `populateVectorContractCanonicalizeMatmulToMMT`, `populateVectorReductionToContractPatterns`, `populateDropInnerMostUnitDimsXferOpPatterns`, `populateSinkVectorOpsPatterns`, `populateSinkVectorMemOpsPatterns`, `populateChainedVectorReductionFoldingPatterns`, `populateBreakDownVectorReductionPatterns`, and `populateElementwiseToVectorOpsPatterns`.
- Major rewrite patterns include `MultiReduceToContract`, `CombineContractABTranspose`, `CombineContractResultTranspose`, `CombineContractBroadcastMask`, bitcast bubbling/breakdown patterns, transfer unit-dim drop patterns, `CanonicalizeContractMatmulToMMT`, extension folding into contractions, chained reduction folding, and `FoldArithToVectorOuterProduct`.
- Helper logic works with `AffineMap`, iterator attributes, vector masks, `VectorType` shape/scalable-dim metadata, `MaskingOpInterface`, `MaskableOpRewritePattern`, `OpTrait::Elementwise`, and `PatternRewriter` cloning/replacement APIs.

## Control Flow
Pattern implementations are mostly local match-and-rewrite routines. They first reject unsupported shapes, masks, rank mismatches, dynamic positions, multi-use producers, scalable vectors, or unsupported iterator maps, then create replacement vector operations using adjusted affine maps, inserted `vector.shape_cast`, `vector.extract`, `vector.insert_strided_slice`, `vector.transfer_*`, or arithmetic ops. The contraction rewrites compose transpose/broadcast maps into `vector.contract`, compress unused dimensions, and optionally rebuild masks with shape casts. Unit-dimension rewrites insert shape casts around elementwise, transpose, and `scf.for` iter-args. Reduction rewrites either turn add-of-mul multidimensional reductions into `vector.contract`, fold chained reductions, or extract small 1-D reductions into scalar arithmetic chains.

## Dependencies
The file depends on Arith, MemRef, SCF, Vector IR, vector rewrite-pattern and utility headers, dialect utility indexing/structured-op helpers, builtin type/location/matcher/pattern APIs, and LLVM ADT helpers. It is registered through Vector transform headers and ultimately linked as part of the vector transform library rather than standing alone.

## Integration Points
Passes and transform operations import these population functions to build `RewritePatternSet`s for vector canonicalization and lowering pipelines. The generated enum attribute include at the end provides TableGen-backed vector transform enums. Several rewrites depend on Vector dialect interfaces, especially maskable/masking operations and vector unroll/canonicalization contracts enforced by Vector IR verifiers.

## Risks
Most risks are semantic precondition risks: affine-map composition for contractions must preserve iterator/result meaning, masked contraction broadcasting can only drop leading unit mask dimensions, memory sinking intentionally requires one-use producers to avoid duplicated loads/stores, and bitcast/reduction breakdowns can generate large IR if applied too broadly. Scalable vectors are rejected in multiple patterns because static slicing logic cannot model vscale safely. Shape-cast insertion assumes downstream folding/canonicalization will remove temporary casts.

## Test/build signals
Build coverage comes from the Vector transform library that compiles this file with Vector, Arith, MemRef, SCF, and utility dependencies. Useful tests are MLIR pattern tests that run vector canonicalization/lowering pipelines and check rewritten `vector.contract`, `vector.transfer_*`, mask materialization, unit-dim dropping, and reduction breakdown IR. Negative tests should cover masked non-unit broadcasts, scalable vectors, multi-use memory producers, and unsupported dynamic extract positions.
