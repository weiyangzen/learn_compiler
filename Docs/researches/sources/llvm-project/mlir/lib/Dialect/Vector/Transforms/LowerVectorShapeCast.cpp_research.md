# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorShapeCast.cpp

## Purpose
This file lowers `vector.shape_cast` into extract/insert and strided-slice operations for fixed vectors, with a separate lowering path for vectors that have a single trailing scalable dimension.

## Important APIs/data structures
The arithmetic helper `inplaceAdd` advances mixed-base index vectors. `ShapeCastOpRewritePattern` handles fixed-width vectors, including leading-one insertion/removal, no-strided-slice cases, and generic atomic-shape decomposition using common suffix and gcd logic. `ScalableShapeCastOpRewritePattern` handles reshape between types whose only scalable dimension is trailing. The public entry point is `populateVectorShapeCastLoweringPatterns`.

## Control Flow
For fixed vectors, the pattern rejects scalable types, compares source/result shapes from the end, recognizes leading-one casts, then decomposes general reshapes into repeated extraction from source suffixes, extraction/insertion of atomic strided slices, and insertion into the result. For scalable vectors, the pattern computes a minimum extraction scalable vector size, walks source and result mixed-base indices, uses `vector.scalable.extract` and `vector.scalable.insert` as needed, and inserts completed scalable subvectors into the result.

## Dependencies
Dependencies include MemRef, UB poison, Vector IR, Vector lowering/rewrite declarations, Vector utilities, builtin types, pattern rewriting, type utilities, LLVM helpers, and numeric algorithms.

## Integration Points
The lowering feeds target-independent Vector pipelines and Transform dialect shape-cast lowering. It is also indirectly important for indexed-access and bufferization rewrites that introduce shape casts around vector load/store operations.

## Risks
The fixed-width generic algorithm is index-heavy and relies on correct common-suffix/gcd decomposition. `inplaceAdd` documents that overflow is not handled correctly, so callers must stay within valid iteration ranges. Scalable handling is limited to a single trailing scalable dimension because more complex scalable shapes lack a stable lower-level representation.

## Test/build signals
Tests should cover leading unit dims, reshape with common suffix, gcd-one cases, generic strided-slice decomposition, trailing scalable reshape, unsupported non-trailing or multiple scalable dimensions, and poison result coverage.
