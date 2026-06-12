# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/BufferizableOpInterfaceImpl.cpp

## Purpose

This file registers external `BufferizableOpInterface` models for Tensor dialect operations. It defines how tensor ops participate in one-shot bufferization: aliasing, read/write effects, allocation behavior, buffer type inference, and the actual rewrites to memref, linalg, bufferization, and tensor helper ops.

## Important APIs/data structures

- External models cover `CastOp`, `CollapseShapeOp`, `ConcatOp`, `DimOp`, `EmptyOp`, `ExpandShapeOp`, `ExtractSliceOp`, `ExtractOp`, `FromElementsOp`, `GenerateOp`, `InsertOp`, `InsertSliceOp`, `PadOp`, `ParallelInsertSliceOp`, `RankOp`, `ReshapeOp`, and `SplatOp`.
- Bufferization infrastructure types include `BufferizableOpInterface`, `DstBufferizableOpInterfaceExternalModel`, `AnalysisState`, `BufferizationState`, `BufferizationOptions`, `BufferLikeType`, `AliasingValueList`, and `BufferRelation`.
- Helper routines include local `createStores`, `lowerGenerateLikeOpBody`, and template `insertSliceOpRequiresRead`.

## Control flow

For each op, the external model declares whether operands read or write memory, whether results allocate, and which operands/results alias. Bufferization methods then replace tensor ops with buffer-level equivalents.

Cast becomes `memref.cast` or a no-op. Collapse and expand become memref reshape ops, with collapse copying through a fresh identity-layout buffer when the source layout is not guaranteed collapsible. Dim/rank become memref metadata ops. Empty, from-elements, generate, pad, splat, and concat allocate result buffers. Extract-slice becomes `memref.subview`; extract becomes `memref.load`; insert becomes `memref.store`; insert-slice and parallel-insert-slice create destination subviews and copy source buffers. Generate-like tensor bodies are lowered to `linalg.map`, with tensor yield converted to linalg yield.

Registration attaches all models, loads arith and linalg dialects because bufferization creates those ops, and registers Tensor subset insertion interface models needed by bufferization.

## Dependencies

The file depends on Affine and Arith dialects, Bufferization interfaces and ops, destination-style bufferization support, Linalg, MemRef, Tensor IR, Tensor subset insertion models, static-value utilities, builtin type interfaces, and operation/effect infrastructure.

## Integration points

- `registerBufferizableOpInterfaceExternalModels` is the public hook for one-shot bufferization setup.
- It integrates Tensor operations with memref lowering and bufferization alias/conflict analysis.
- It relies on `allocateTensorForShapedValue`, `getBuffer`, `getBufferType`, `replaceOpWithBufferizedValues`, and `options.createMemCpy`.
- `ParallelInsertSliceOpInterface` is designed for `forall`/parallel combining semantics and erases the terminator-style op after emitting the copy outside the in-parallel terminator.
- Pad bufferization reuses Tensor-level `InsertSliceOp`, allowing later Tensor insert-slice bufferization to perform the final copy.

## Risks

- Aliasing classifications are conservative in places, especially collapse shape where runtime layout may force allocation.
- Insert-slice bufferization warns in comments that out-of-place behavior inside loops can be catastrophic; scheduling can dominate performance.
- Memory-space support is missing for generate, splat, and concat when `defaultMemorySpaceFn` returns a non-null attribute.
- Reshape and collapse may allocate/copy to satisfy identity-layout or collapsibility requirements, which can surprise analyses expecting view-only behavior.
- Parallel insert slice relies on implicit in-place semantics and custom deallocation movement around `ForallOp`-style terminators.
- From-elements store generation assumes static shape traversal and creates constants up to the maximum dimension.

## Test/build signals

Build signals are successful compilation of `MLIRTensorTransforms` with Bufferization, MemRef, Linalg, Arith, and Tensor dependencies. Test signals should cover bufferization of all registered ops, alias/read/write analysis expectations, memref type inference for casts/slices/reshapes, collapse with non-collapsible layouts, pad/generate/splat lowering to `linalg.map`, concat copies into subviews, insert-slice full overwrite versus partial read behavior, and parallel insert slice inside combining operations.
