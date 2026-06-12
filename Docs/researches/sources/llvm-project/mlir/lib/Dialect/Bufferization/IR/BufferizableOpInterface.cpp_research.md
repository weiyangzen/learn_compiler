# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/IR/BufferizableOpInterface.cpp

## Purpose
Implements core bufferization interface behavior, analysis defaults, option handling, alias traversal helpers, tensor-copy insertion support, buffer type inference, and fallback behavior for unknown ops.

## Important APIs/data structures
Includes generated `BufferizableOpInterface.cpp.inc`. Key handwritten APIs are `AnalysisState`, `BufferizationState`, `BufferizationOptions`, `OpFilter`, `allocateTensorForShapedValue`, `getBuffer`, `getBufferType`, `replaceOpWithBufferizedValues`, `getMemRefType*`, and default interface methods under `bufferization::detail`.

## Control Flow
Analysis methods query a bufferizable op if allowed by `BufferizationOptions`; otherwise they fall back to conservative unknown-op behavior. Reverse use-def traversal follows aliasing operands with configurable restrictions such as equivalent-only, in-place-only, and same-type-or-cast-only. Conflict resolution inserts `alloc_tensor` copies for out-of-place tensor operands or, when safe, for smaller aliasing results. Buffer creation replaces `to_tensor`/`to_buffer` pairs when possible or inserts `ToBufferOp` after the value definition. Replacement of tensor results uses temporary `ToTensorOp` bridges so remaining tensor users stay valid while bufferization proceeds.

## Dependencies
Uses Arith utilities, Bufferization IR, Func, MemRef, Tensor dialects, control-flow interfaces, type utilities, `RegionBranchOpInterface`, and generated interface code.

## Integration Points
This is the central API used by one-shot bufferization, transform ops, dialect-specific external models, and bufferization passes. It also stores symbol table collections through `BufferizationState`.

## Risks
Fallbacks are deliberately conservative and can introduce copies or reject complete bufferization. Memory-space inference can fail when neither source buffers nor default memory-space callbacks provide an attribute. Unranked tensor copying is explicitly unsupported. Alias traversal correctness is critical for in-place analysis and copy elision.

## Test/build signals
Build requires generated interface code and dialect dependencies. Tests should exercise in-place/out-of-place decisions, function boundary type conversion, unknown op filtering, memory-space inference, `to_tensor`/`to_buffer` cleanup, repetitive/parallel region queries, and unranked error paths.
