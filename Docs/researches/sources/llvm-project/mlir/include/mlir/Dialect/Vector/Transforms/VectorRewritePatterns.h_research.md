# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/VectorRewritePatterns.h

## Purpose
This header is the main declaration surface for Vector dialect rewrite pattern population. It collects APIs for contraction canonicalization, transfer splitting, vector op sinking, reduction rewrites, slice decomposition, unrolling, unit-dimension cleanup, transfer flattening, bitcast bubbling, mask materialization, narrow-type emulation, and vector linearization.

## Important APIs/Data Structures
`UnrollVectorOptions` is the primary data structure. It contains a filter callback, a native-shape callback or fixed native shape setter, and an optional traversal-order callback. The file declares many `populate*Patterns` functions that append concrete patterns to `RewritePatternSet`. It also declares utility rewriters such as `sliceTransferIndices`, `rewriteBitCastOfTruncI`, `rewriteExtOfBitCast`, and vector linearization setup functions using `TypeConverter` and `ConversionTarget`.

## Control Flow
The file itself is declarative, but its APIs organize rewrite pipelines around explicit pattern registration. A client picks a subset of transformations, configures options such as pattern benefit or unroll target shape, and runs MLIR pattern application or dialect conversion. Some APIs are compositional: for example, insert/extract strided-slice transforms include decomposition patterns, and memref flattening can be combined with vector narrow type emulation.

## Dependencies
The header includes Vector IR, Vector utilities, pattern matching, and generated enum declarations from `VectorTransformsEnums.h.inc`. It forward declares `ConversionTarget`, `TypeConverter`, `RewritePatternSet`, `arith::NarrowTypeEmulationConverter`, and several operation classes. It depends on enum attributes generated from `VectorTransformsBase.td` through the included generated header.

## Integration Points
Passes and transform operations use this file to seed rewrite sets for vector lowering. It integrates with transfer op lowering, LLVM-oriented vector linearization, narrow integer emulation, memref flattening, and canonicalization pipelines that prepare Vector IR for lower-level dialects.

## Risks
Several declared rewrites intentionally change program shape and may affect precision or performance. Chained reduction folding can change floating-point reduction order. Narrow-type bitcast rewrites are documented as little-endian only. Unrolling assumes divisibility of vector sizes by target shapes. Pattern benefit ordering can materially affect convergence and generated IR.

## Test/Build Signals
Build signals include successful generation of `VectorTransformsEnums.h.inc` and successful linkage of the declared functions. Tests should exercise each population group through MLIR rewrite pipelines, including masked operations, rank-changing slices, scalable vector rejection paths, narrow-type emulation, linearization legality, and endian-sensitive rewrites.
