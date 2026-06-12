# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUUnroll.cpp

## Purpose

`XeGPUUnroll.cpp` provides reusable rewrite patterns that split large XeGPU tensor descriptor, memory, matrix, DPAS, gather/scatter, convert-layout, and vector multi-reduction operations into smaller operations with a target native tile shape. It does not define a standalone pass in this file; instead, it exposes `mlir::xegpu::populateXeGPUUnrollPatterns(...)` for pass pipelines that configure `xegpu::UnrollOptions`.

The file is a blocking/tile transformation utility. It rewrites operations by packing larger vector or tensor descriptor values into tile values, creating one operation per tile, and unpacking tile results back into the original type when the source op produced a value.

## Important APIs/data structures

- `populateXeGPUUnrollPatterns(RewritePatternSet &, const xegpu::UnrollOptions &)` is the exported integration point.
- `UnrollPattern<SourceOp>` is the shared base for all rewrite patterns. It owns `xegpu::UnrollOptions` and centralizes target-shape lookup, type computation, packing, and unpacking.
- `xegpu::UnrollOptions` supplies:
  - `filterConstraint`, an optional per-op filter.
  - `nativeShape`, a callback returning the target tile shape.
  - `getUnrolledTypes`, which maps original shaped types to tile types.
- `pack(...)` decomposes vector values with `xegpu::extractVectorsWithShapeFromValue` or tensor descriptors with an `UnrealizedConversionCastOp` carrying blocking attributes.
- `unpack(...)` assembles vector tile results with `xegpu::createVectorWithShapeFromValues` or tensor descriptors with an `UnrealizedConversionCastOp`.
- `computeUnrolledOffsets(...)` walks `StaticTileOffsetRange` over a tensor descriptor shape and adds tile offsets to the original dynamic/static offsets.
- Internal blocking attributes on unrealized casts are named `__xegpu_blocking_pack__`, `__xegpu_blocking_unpack__`, and `__xegpu_blocking_tile_shape__`.

The concrete patterns are:

- `UnrollCreateNdOp`, `UnrollPrefetchNdOp`, `UnrollLoadNdOp`, `UnrollStoreNdOp`.
- `UnrollDpasOp`, `UnrollDpasMxOp`.
- `UnrollLoadGatherOp`, `UnrollStoreScatterOp`.
- `UnrollLoadMatrixOp`, `UnrollStoreMatrixOp`.
- `UnrollConvertLayoutOp`.
- `UnrollMultiReductionOp`.

## Control Flow

Every pattern first asks `getTargetShape(op)`. If filtering rejects the op, no native shape callback is present, or the callback declines to provide a tile shape, the pattern fails without rewriting.

Descriptor and memory patterns:

- `UnrollCreateNdOp` creates a single layout-preserving descriptor with an unrolled descriptor type, then unpacks it back to the original descriptor type.
- `UnrollPrefetchNdOp`, `UnrollLoadNdOp`, and `UnrollStoreNdOp` pack the original descriptor into the target descriptor type, iterate tile offsets with `computeUnrolledOffsets`, and emit per-tile prefetch/load/store operations. Load results are unpacked into the original vector; store values are packed before per-tile stores.
- Layout attributes are preserved after dropping instruction data with `dropInstData()`.

DPAS patterns:

- `UnrollDpasOp` interprets the native shape as `[M, K, N]`. It packs A as `[M, K]`, B as `[K, N]`, and accumulator/result as `[M, N]`. It emits nested `m`, `n`, and `k` loops where each output tile accumulates through the K tiles, then unpacks the output tile list.
- `UnrollDpasMxOp` extends this to `[M, K, N, S]` and additionally tiles optional A/B scale operands as `[M, S]` and `[S, N]`.

Gather/scatter patterns:

- `UnrollLoadGatherOp` and `UnrollStoreScatterOp` tile payload vectors, offsets, and masks. For chunked operations, masks and offsets have one fewer dimension, so the pattern tiles their base shape, duplicates masks for each blocked chunk, and increments offsets by chunk strides using vector broadcasts and `arith.addi`.
- Load-gather results are unpacked; store-scatter values are packed and per-tile stores are emitted.

Matrix patterns:

- `UnrollLoadMatrixOp` and `UnrollStoreMatrixOp` iterate `StaticTileOffsetRange` over the vector payload shape, add offsets with `xegpu::addElementwise`, create per-tile matrix loads/stores, and drop instruction data from layout attributes.

`UnrollConvertLayoutOp` strips instruction data from input and target layouts, tiles the vector operand, applies per-tile `xegpu.convert_layout`, and unpacks the result. Scalar convert-layout is treated as a no-op.

`UnrollMultiReductionOp` unrolls `vector.multi_reduction` by extracting source tiles. For each non-reduced tile position, it elementwise-reduces all tiles along the reduced dimensions first, then performs one `vector.multi_reduction` with the matching accumulator slice, and inserts the result into an initialized output vector. This avoids long chains of multidimensional reduction ops.

## Dependencies

This file depends on MLIR Arith, vector ops, indexing utilities, XeGPU IR, XeGPU transform declarations, `XeGPULayoutImpl.h`, and `XeGPUUtils.h`. It uses `StaticTileOffsetRange`, shaped type utilities, vector extract/insert slice operations, arithmetic reduction helpers, and XeGPU layout helpers.

It is listed in the `MLIRXeGPUTransforms` CMake library, so compile errors surface when building that library. It includes generated pass declarations but only exports pattern population in this file.

## Integration Points

- The exported pattern population function is consumed by XeGPU passes that know the desired hardware/native tile shape.
- Blocking pack/unpack casts are an explicit contract with later passes or cleanup routines that understand the `__xegpu_blocking_*__` attributes.
- Layout propagation and distribution passes can feed this file through `xegpu::UnrollOptions` and through layout attributes whose instruction data needs to be stripped before per-tile ops.
- DPAS unrolling integrates with XeGPU target-specific lowering by producing smaller DPAS/DPAS-MX ops that match native instruction shapes.
- Vector multi-reduction unrolling feeds later vector lowering with smaller vector reductions and elementwise arithmetic.

## Risks

- Correctness depends on `nativeShape` returning a shape compatible with the source operation rank and evenly dividing source shapes. Some patterns assert after computing shape ratios.
- Tensor descriptor pack/unpack uses `UnrealizedConversionCastOp` as an intermediate representation. Later handling must preserve and eventually resolve these casts.
- Gather/scatter chunk handling assumes chunk size is divisible by the blocked last dimension; otherwise offset duplication and chunk splitting can be wrong or fail later.
- DPAS index ordering is hand-coded. A/B/C tile packing must match the expected matrix multiplication loop nest.
- `UnrollDpasMxOp` stores `newDpasMxOp` and pushes it after the inner K loop; the pattern assumes at least one K iteration and a valid final op for each output tile.
- `UnrollConvertLayoutOp` only handles target convert-layout ops with non-empty instruction data and compatible vector types after stripping instruction data.
- Multi-reduction unrolling currently requires vector results, divisible dimensions, and an accumulator slice matching the kept tile shape.

## Test/build signals

- Build coverage comes through `MLIRXeGPUTransforms` and any pass using `populateXeGPUUnrollPatterns`.
- Tests should configure `UnrollOptions` with known native shapes and verify that large ops are replaced by the expected number of tiled ops.
- FileCheck signals should include blocking pack/unpack unrealized casts for tensor descriptors, per-tile offset arithmetic, instruction-data-stripped layout attributes, and reconstruction of load/reduction results.
- DPAS tests should cover M/K/N tiling with and without accumulators; DPAS-MX tests should include optional scale operands.
- Gather/scatter tests should include chunked and unchunked cases, mask/offset tiling, duplicated masks, and incremented offsets.
- Negative tests should cover rank mismatches, non-divisible shapes, unsupported scalar reduction results for multi-reduction, and convert-layout cases without instruction data.
