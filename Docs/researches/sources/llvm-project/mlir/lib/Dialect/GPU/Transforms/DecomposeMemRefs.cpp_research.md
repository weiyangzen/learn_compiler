# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/DecomposeMemRefs.cpp

## Purpose

`DecomposeMemRefs.cpp` implements the GPU decompose-memrefs pass, which flattens ranked memref loads, stores, and subviews inside `gpu.launch` bodies into lower-rank or reinterpret-cast forms based on explicit strided metadata.

## Important APIs/data structures

- `inferCastResultType` creates a rank-0 memref type with strided offset metadata for flattened element access.
- `getFlatOffsetAndStrides` extracts base buffer, computes linearized offset, and composes subview strides with source strides.
- `getFlatMemref` builds a rank-0 `memref.reinterpret_cast` for a load/store element.
- `FlattenLoad`, `FlattenStore`, and `FlattenSubview` are greedy rewrite patterns for `memref.load`, `memref.store`, and `memref.subview`.
- `GpuDecomposeMemrefsPass` applies the patterns greedily.
- `populateGpuDecomposeMemrefsPatterns(RewritePatternSet &)` registers the three patterns.

## Control Flow

Each pattern first checks that the operation is inside a `gpu.launch`, that the source memref rank is nonzero, and that the layout is identity or strided. Loads and stores compute a flat element offset from indices, create a rank-0 reinterpret cast of the base buffer, and replace the operation with a scalar load/store on that flat memref. Subviews compute the flattened base offset and composed strides, drop subview-elided dimensions, and replace the subview with a reinterpret cast using final sizes and strides. The pass applies these patterns greedily to the current operation.

## Dependencies

The file depends on affine ops/expressions, GPU IR and pass definitions, memref IR, dialect indexing utilities, builders, pattern rewriting, and the greedy pattern rewrite driver.

## Integration Points

The pass prepares memref operations inside GPU launch bodies for lower-level GPU conversions that prefer explicit base-plus-offset metadata. It composes with memref metadata extraction and later GPU/LLVM lowering pipelines.

## Risks

The pass only handles operations inside `gpu.launch`, not outlined `gpu.func` or `gpu.module` bodies unless represented through launch nesting. Non-identity and non-strided layouts are rejected. Flattening relies on correct source strides/offset metadata and careful insertion of `memref.extract_strided_metadata` near the source definition. Dynamic offsets and strides are supported through `OpFoldResult`, but incorrect composition would affect memory addressing.

## Test/build signals

Build signals are successful compilation of the generated `GpuDecomposeMemrefsPass`. Test signals include greedy rewrites of load/store/subview inside `gpu.launch`, no rewrites outside launches, rejection of unsupported layouts, correct linearized offsets for static and dynamic strided memrefs, and downstream lowering accepting the flattened memref forms.

