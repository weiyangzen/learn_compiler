# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorUnroll.cpp

## Purpose
This file implements Vector dialect unrolling patterns that tile large vector operations into smaller native-shaped operations. It covers transfer reads/writes, contractions, reductions, elementwise ops, transposes, gathers, loads/stores, broadcasts, to/from-elements, steps, masks, shape casts, bitcasts, interleaves, and deinterleaves.

## Important APIs/data structures
- Public helpers include `sliceTransferIndices`, `populateVectorUnrollPatterns`, `populateVectorToElementsUnrollPatterns`, and `populateVectorFromElementsUnrollPatterns`.
- The central option carrier is `vector::UnrollVectorOptions`, especially its `nativeShape`, `filterConstraint`, and `traversalOrderCallback` hooks.
- `getTargetShape` queries `VectorUnrollOpInterface::getShapeForUnroll`, checks integral shape ratios with `computeShapeRatio`, and skips already-native shapes.
- `StaticTileOffsetRange` drives deterministic tile traversal. `OffsetMapInfo` enables `MapVector<SmallVector<int64_t>, Value>` accumulator caches for contraction and multidimensional reduction unrolling.

## Control Flow
Each pattern obtains a target shape, iterates static tile offsets, extracts operand slices, clones or creates a smaller op, and reassembles results with `vector.insert_strided_slice` or chained accumulators. Transfer unrolling adjusts source indices through permutation maps. Contraction and multidimensional reduction unrolling cache partial accumulator slices so reduction tiles update the correct destination region. Elementwise, load/store, gather, transpose, broadcast, mask, shape-cast, bitcast, interleave, and deinterleave patterns specialize slice/extract/insert logic for their operation semantics. The public population function registers all unroll patterns into a caller-provided `RewritePatternSet`.

## Dependencies
The file depends on Affine operations for index adjustment, dialect indexing utilities, Vector lowering and transform headers, `VectorUnrollOpInterface`, LLVM `MapVector`, debug logging, and interleaved formatting helpers. It uses arith constants/adds for offsets and Vector IR operations for all extraction/reassembly.

## Integration Points
This is consumed by vector lowering pipelines that choose native hardware or backend vector shapes through `UnrollVectorOptions`. Operation interfaces in Vector IR define which ops can be unrolled and which shape should be considered the source shape. Transfer and tensor/memref semantics are preserved by creating new transfer ops with adjusted bases, indices, permutation maps, and in-bounds attributes.

## Risks
The unrolling is shape-sensitive: non-integral ratios, rank mismatches, dynamic/scalable dimensions, masked transfer ops, and unsupported contiguous shape-cast cases are deliberately rejected. Incorrect offset mapping can silently produce wrong lanes, especially in contractions where operand/result maps differ. Unrolling can greatly expand IR, so caller constraints and target-shape selection are important. Several patterns use zero initialization as an assembly seed, which must be safe because every inserted tile should overwrite the relevant result slice.

## Test/build signals
Build signals come from compiling Vector transforms against VectorInterfaces and Affine. Tests should exercise each registered op family with integral and non-integral target shapes, custom traversal order, tensor transfer-write chaining, contraction/reduction accumulator reuse, and newer shape-cast/bitcast/interleave/deinterleave patterns. FileCheck-style MLIR tests can verify tile offsets, adjusted indices, and final `insert_strided_slice` assembly.
