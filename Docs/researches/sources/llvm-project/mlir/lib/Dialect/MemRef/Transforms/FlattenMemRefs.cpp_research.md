# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/FlattenMemRefs.cpp

## Purpose
This file implements flattening of multi-rank memref operations into one-dimensional memref operations. It linearizes indices and creates reinterpret casts so load/store and selected vector operations access flattened buffers.

## Important APIs/data structures
Key helpers are `getFlattenMemrefAndOffset`, `needFlattening`, `checkLayout`, `getTargetMemref`, `replaceOp`, and `canBeFlattened`. Rewrite templates include `MemRefRewritePattern` for access operations and `AllocLikeFlattenPattern` for `memref.alloc`/`memref.alloca`. It uses `memref::LinearizedMemRefInfo` and `memref::getLinearizedMemRefOffsetAndSize` from MemRefUtils.

## Control Flow
Access patterns first check that the target memref has rank greater than one and either identity or strided layout. They extract metadata, compute a linearized offset, reinterpret-cast the memref to one dimension, and rebuild the access with a single index. Alloc-like patterns avoid using the allocation result before definition; they compute flat extent from mixed sizes and static strides, create a one-dimensional alloc/alloca, and replace the original with a reinterpret cast back to the original type.

## Dependencies
Dependencies include Affine, Arith, MemRef IR, MemRef transforms, MemRefUtils, indexing and static value utilities, Vector IR, pattern matching, greedy rewrite, attributes, builders, builtin types, and `llvm::TypeSwitch`.

## Integration Points
`populateFlattenMemrefOpsPatterns` registers memref load/store and alloc-like flattening. `populateFlattenVectorOpsOnMemrefPatterns` registers vector load/store, masked load/store, and transfer read/write flattening. `populateFlattenMemrefsPatterns` combines both, and `FlattenMemrefsPass` applies them greedily while declaring Affine, Arith, MemRef, and Vector dialect dependencies.

## Risks
Only int/float element types are accepted in alloc-like flattening because bit widths are required. Dynamic offsets and dynamic strides on alloc-like operations are rejected. Vector transfer flattening is limited to identity or minor-identity permutation maps with all in-bounds dimensions. Rebuilt vector transfers intentionally drop some original transfer attributes, so tests must pin supported semantics.

## Test/build signals
Tests should check multi-rank memref load/store, vector access flattening, alloc/alloca flattening with static and dynamic sizes, non-identity strided layouts, unsupported dynamic strides, and vector transfer rejection cases. Build coverage requires the MemRef transforms library to link against MemRefUtils and Vector dialect.
