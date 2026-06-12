# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/VectorContractToPackedTypeDotProduct.cpp

## Purpose

`VectorContractToPackedTypeDotProduct.cpp` lowers BF16 and int8 vector outer-product contractions to packed X86 dot-product operations. It handles native VNNI layout directly and can pack paired flat-layout vector loads into VNNI order before emitting AVX/AVX512/AVX10 dot products.

## Important APIs/data structures

- `VectorContractToPackedTypeDotProduct` is an `OpRewritePattern<vector::ContractionOp>`.
- `isNonUnitDimOperandShuffled()` detects whether a non-unit input is already produced by a VNNI packing shuffle.
- `rewriteUses()` redirects contraction and `scf.for` uses of a read result to the packed replacement.
- `packNonUnitDimOperandToVNNI()` reads two flat vectors, applies hard-coded BF16 or int8 shuffle masks, shape-casts back to the original packed vector type, and rewrites the paired contractions.
- Lowered operations include `x86.avx512.dot_bf16`, `x86.avx10.dot_int8`, and `x86.avx.dot_int8`.
- The public entry point is `x86::populateVectorContractToPackedTypeDotProductPatterns()`.

## Control Flow

The pattern accepts ADD contractions over BF16 or signless int8. It selects blocking factor 2 for BF16 and 4 for int8, detects VNNI layout, verifies the accumulator is a vector with one non-unit result dimension, and restricts the non-unit dot-product length to 4, 8, or 16.

It then determines which side is the unit operand and which side carries the result-width dimension. For flat layout, it requires the reduction dimension to match the blocking factor, finds a paired contraction if the non-unit operand is not already shuffled, optionally shuffles accumulator reads and writes around the pair, and packs the non-unit operand into VNNI order with `vector.transfer_read` and `vector.shuffle`.

Finally, the rewrite flattens the non-unit vector to `blockingFactor * resultWidth`, flattens the unit vector to the blocking factor, bitcasts and broadcasts the unit side through `i32` vectors, bitcasts back to the packed input type, emits the appropriate BF16 or int8 dot-product op with the flattened accumulator, shape-casts the result back to the original accumulator type, and replaces the contraction.

## Dependencies

This file depends on linalg interfaces, SCF, vector, X86 dialect ops, X86 utilities, arith and UB operations, pattern rewrite support, and greedy rewrite driver headers. It relies on shared utility functions for VNNI detection, pair validation, and accumulator read/write tracing.

## Integration Points

The pattern forms the AVX/AVX512/AVX10 packed dot-product path for X86 vector contractions. It integrates with flat-layout accumulator shuffling helpers shared with the BF16-to-FMA path, and with upstream vector loads that expose source memrefs and indices. Downstream target lowering must support the chosen X86 dot-product op variant.

## Risks

The flat-layout path mutates paired read results and accumulator traffic, so the correctness of pair detection, operation ordering, and hard-coded masks is critical. The int8 dimension check appears narrow and should be covered by tests for all accepted widths. The pattern assumes read-like non-unit operands and may fail if earlier canonicalizations introduce different producer chains. New vector widths or target-specific dot-product forms require synchronized mask and op-selection updates.

## Test/build signals

Build signals include successful linking against X86 dialect, SCF, linalg, vector, and utility libraries. Test signals should cover BF16 VNNI, int8 VNNI, flat BF16 packing, flat int8 AVX2-sized and AVX10-sized masks, accumulator shuffle insertion, already-shuffled inputs, missing pair rejection, and FileCheck evidence for the expected dot-product op and bitcast/broadcast sequence.
