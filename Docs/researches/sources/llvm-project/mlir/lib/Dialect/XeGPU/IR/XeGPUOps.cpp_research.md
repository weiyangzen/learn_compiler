# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/IR/XeGPUOps.cpp

## Purpose

`XeGPUOps.cpp` implements builders and verifiers for XeGPU operations. It enforces tensor descriptor, load/store, gather/scatter, DPAS, matrix, conversion, and truncation invariants so XeGPU IR remains well-typed and layout-compatible before lowering.

## Important APIs/data structures

- Helper functions include `makeString()`, `getShapeOf()`, `isReadHintOrNone()`, `isWriteHintOrNone()`, `isValidGatherScatterBufferParams()`, `IsValidMatrixOpParams()`, `verifyLayoutDistributable()`, `verifyDpasDimensions()`, and `verifyDpasAccumulator()`.
- Builders are implemented for `CreateNdDescOp`, `PrefetchNdOp`, `LoadNdOp`, `StoreNdOp`, `LoadGatherOp`, `StoreScatterOp`, `LoadMatrixOp`, and `StoreMatrixOp`.
- Verifiers are implemented for descriptor creation, prefetch/load/store ND ops, scalar/gather/scatter prefetch/load/store ops, `DpasOp`, `DpasMxOp`, `ConvertLayoutOp`, matrix ops, and `TruncfOp`.
- The file includes generated XeGPU attribute interfaces, enums, and op classes at the end.

## Control Flow

Descriptor builders split mixed static/dynamic shape and stride operands and elide redundant static memref attributes when the source memref already carries the same fully static metadata. Descriptor verification checks source/result memory-space consistency, rank consistency, element-type consistency for memrefs, and required shape/stride metadata for integer pointer sources.

ND load/store verification validates cache hint direction, tensor descriptor rank, offset rank, SIMT versus SIMD shape conventions, optional packed/transpose behavior, array-length conventions, and anchor-layout distributability. Gather/scatter verification validates cache hints, memref element type, chunk size, mask/offset/value shape relationships, and layout distribution.

DPAS verifiers check optional layouts for A, B, and result, accumulator type equality, M/N/K shape compatibility, and extra scale tensor compatibility for `DpasMxOp`. Matrix op verifiers share `IsValidMatrixOpParams()` to enforce memdesc rank, shape bounds, subgroup block I/O restrictions, row-major requirements, block shape, strides, and layout distributability.

## Dependencies

The implementation depends on arith utilities, indexing utilities, static value utilities, XeGPU IR definitions, MLIR builders, type utilities, view-like interface support, vector types, memref types, and generated XeGPU TableGen output. It also uses LLVM debug support.

## Integration Points

These builders and verifiers are the front line for all passes that create XeGPU IR. Transform and lowering passes rely on these invariants when manipulating tensor descriptors, layout attributes, loads/stores, DPAS operations, and matrix operations. The array-length optimization pass depends on `LoadNdOp` accepting both 3D array-length and stacked-2D result shape conventions.

## Risks

Verifier behavior encodes several target-specific shape conventions, so changes in layout semantics or array-length representation can break existing passes. Some invalid attributes only emit warnings and continue, such as ignored transpose or packed attributes in unsupported cases. SIMT/SIMD mode detection is shape-based and can reject unusual but potentially valid distributions. DPAS shape checks are strict and may need extension for future packed forms.

## Test/build signals

Build signals include successful compilation with generated XeGPU op/enum/interface includes. Test signals should include verifier-positive and verifier-negative MLIR tests for descriptor sources, memory spaces, cache hints, ND load/store SIMT and SIMD shapes, array length, packed and transpose behavior, gather/scatter mask/offset chunk rules, DPAS and DPAS-MX dimensions/scales, matrix subgroup block I/O, convert-layout compatibility, and truncation width checks.
