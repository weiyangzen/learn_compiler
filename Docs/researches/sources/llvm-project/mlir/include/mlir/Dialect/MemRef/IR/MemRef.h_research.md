# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/IR/MemRef.h

## Purpose
This is the main public C++ header for the MemRef dialect. It exposes generated dialect and op declarations plus utility functions for ranges, casts, memref/tensor type conversion, deallocation discovery, mixed sizes, and canonical rank-reducing subviews.

## Important APIs/data structures
Manual APIs include `operator<<(raw_ostream &, const Range &)`, `getOrCreateRanges`, `memref::foldMemRefCast`, `getTensorTypeFromMemRefType`, `findDealloc`, `getMixedSize`, `getMixedSizes`, and `createCanonicalRankReducingSubViewOp`. It includes generated `MemRefOpsDialect.h.inc` and `MemRefOps.h.inc`.

## Control flow
The header itself has no runtime flow beyond declarations. Utility implementations are elsewhere, but the intended flow is for builders and patterns to query or create range values, fold memref casts into users, discover deallocs, and construct rank-reducing subviews.

## Dependencies
Dependencies include Arith, memory access interfaces, reshape utilities, core dialect support, alignment/cast/control-flow/infer/memop/memory-slot/shaped/side-effect/view-like interfaces, optional support, and generated MemRef op declarations.

## Integration points
MemRef transformations, bufferization, lowering, canonicalization, and analyses include this header for MemRef ops and common utilities. The memory slot and memory access interfaces connect MemRef ops to promotion and memory analyses.

## Risks
Utilities such as `findDealloc` intentionally return `std::nullopt` when more than one deallocation exists, so callers must distinguish unknown from absent. Rank-reducing subview construction must match target shapes exactly. Folding casts into arbitrary operations depends on operation-specific operand legality.

## Test/build signals
Compilation of MemRef dialect users validates generated declarations and includes. Unit or lit tests should cover range creation, memref cast folding, memref-to-tensor type conversion, dealloc discovery edge cases, mixed dynamic/static sizes, and canonical rank-reducing subviews.
