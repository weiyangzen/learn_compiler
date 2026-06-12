# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/VectorContractToAMXDotProduct.cpp

## Purpose

`VectorContractToAMXDotProduct.cpp` lowers BF16 and int8 `vector.contract` operations into X86 AMX tile loads, tile dot-products, and tile stores. It supports a single in-block contraction case and loop-carried reduction cases, including online packing for flat RHS layouts.

## Important APIs/data structures

- `VectorContractToAMXDotProduct` is an `OpRewritePattern<vector::ContractionOp>`.
- `collapseInnerDims()` collapses the last two dimensions of VNNI memrefs so AMX tile loads see packed element rows.
- `getSrcIndxValue()` extracts the source memref and index values from `vector.transfer_read` or `vector.load`, optionally dropping the VNNI innermost index and collapsing source shape.
- `validateContractOps()` enforces AMX-friendly dimensions: accumulator dims must be 16 or 1, lhs/rhs dims must be 16, 1, and one blocking-factor dimension.
- `createTileLoads()`, `performShuffle()`, `packInputs()`, `createTiledDp()`, `createTileZeros()`, and `createLoops()` build tile load, software packing, tiled multiply, and replacement loop bodies.
- The public entry point is `x86::populateVectorContractToAMXDotProductPatterns()`.

## Control Flow

The pattern accepts ADD contractions over BF16 or signless int8, selecting blocking factor 2 for BF16 and 4 for int8. It detects VNNI layout, verifies accumulator element type (`f32` for BF16 and `i32` for int8), and requires accumulator read/write provenance through vector load/transfer-read and vector store/transfer-write.

In the simple case where accumulator read, contraction, and write are in the same block, the rewrite extracts lhs/rhs/acc memrefs and indices, emits AMX tile loads, optionally builds a temporary packed RHS buffer for flat layout, emits `amx.tile_mulf` or `amx.tile_muli`, stores the tile result back to the accumulator buffer, and erases the old vector write.

In loop-carried reduction cases, it discovers one or two surrounding `scf.for` loops, gathers all associated contractions in the innermost loop, validates matching sources and pairs, initializes tile accumulators with `amx.tile_zero`, and synthesizes replacement loops. VNNI input can be loaded directly after collapsing dimensions. Flat input uses a two-slot packed buffer and software-pipelined shuffles around inner/outer loop boundaries. After the new loop computes tile results, the pattern writes back to the accumulator memref, with extra reshuffling/addition for flat layouts.

## Dependencies

The file depends on SCF, vector, memref, arith, and X86 AMX/AVX dialect operations, plus X86 utility helpers for VNNI detection, pair validation, read/write tracing, and loop index discovery. It uses `IRMapping` to clone vector load operations into new loop bodies and assumes the input vector operations are backed by memrefs.

## Integration Points

This lowering connects vector contraction IR to AMX dialect operations used by later X86 AMX lowering. It is intended for matrix tile shapes around 16x16 accumulators and interacts with layout conversion utilities used by the other X86 nanokernel rewrites. The pattern consumes existing vector load/transfer-read and store/transfer-write structure rather than introducing a standalone pass pipeline representation.

## Risks

The implementation is intentionally narrow: only loop depth up to two is supported, dimensions are mostly fixed at 16 plus BF16/int8 blocking factors, and many index calculations assume constant or regular loop bounds. Flat-layout software pipelining is complex and relies on correct pair counts, buffer parity, shuffle masks, and spill-loop bounds. Several helper paths dereference expected values after validation, so incomplete provenance from non-load operands or transformed IR can lead to failed matches rather than partial lowering.

## Test/build signals

Build signals include successful compilation with AMX, memref, SCF, vector, and X86 utility dependencies. Test signals should cover simple VNNI BF16/int8 contractions, simple flat RHS packing, one-level and two-level reduction loops, pair-count failures, accumulator read/write block mismatch failures, and FileCheck expectations for `amx.tile_load`, `amx.tile_mulf` or `amx.tile_muli`, `amx.tile_store`, packed-buffer `memref.alloca`, and shuffle loops.
