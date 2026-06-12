# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/Passes.h

## Purpose
Declares the public C++ entry points for MLIR bufferization transform passes and helper transformations that are generated or implemented elsewhere.

## Important APIs/Data Structures
The file exposes generated pass declarations through `GEN_PASS_DECL`, `DeallocHelperMap`, `populateBufferizationDeallocLoweringPattern`, `buildDeallocationLibraryFunction`, `deallocateBuffersOwnershipBased`, `BufferResultsToOutParamsOpts`, `promoteBufferResultsToOutParams`, `DropBufferResultsOpts`, `dropEquivalentBufferResults`, and `createPromoteBuffersToStackPass`. The option structs define allocator, memcpy, filter, signature, and hoisting controls for programmatic users.

## Control Flow
There is no pass body here; callers include this header to create/register passes or invoke helper transforms. The declared helper flow covers creating a deallocation helper function, lowering `bufferization.dealloc`, running ownership-based deallocation over function-like ops, and rewriting module-level function/call signatures for out-parameters or redundant buffer results.

## Dependencies
Includes bufferization interfaces, MemRef ops, and MLIR pass support; it forward-declares module/function/symbol-table/rewrite types to keep the header narrow.

## Integration Points
Integrated by pass implementations, pipeline registration, and downstream tools that need bufferization pass factories or direct transformations. The generated `Passes.h.inc` is produced from the sibling TableGen file.

## Risks
The ABI-style rewrites are whole-module sensitive: mismatched function and call updates leave invalid IR. The deallocation helper relies on alias and ownership conventions, and custom allocation/memcpy callbacks must preserve expected memref semantics.

## Test/Build Signals
Build signals include successful generation/inclusion of `Passes.h.inc` and compilation of bufferization transforms. Behavioral tests should cover one-shot bufferization, deallocation lowering, out-parameter conversion, equivalent-result dropping, and stack promotion.
