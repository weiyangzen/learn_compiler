# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/BufferUtils.cpp

## Purpose
Implements shared utilities for buffer placement and bufferization transformations.

## Important APIs/data structures
Important APIs are `BufferPlacementAllocs::getStartOperation`, `BufferPlacementAllocs::build`, `BufferPlacementTransformationBase`, `getGlobalFor`, `removeSymbol`, and `insertSymbol`.

## Control Flow
`BufferPlacementAllocs::build` walks memory-effect operations, finds operations with exactly one allocation result not in the automatic allocation-scope resource, asks MemRef utilities for the associated dealloc, and records allocation/deallocation pairs when unambiguous. `getStartOperation` uses liveness to place an allocation before its first use in the target block or before the terminator if the first use is nested elsewhere. `getGlobalFor` reuses an existing matching memref global for a tensor constant when possible, otherwise creates a private constant `memref.global`, inserts it through the symbol table, and moves it near the module start.

## Dependencies
Uses BufferizableOpInterface, Bufferize utilities, MemRef dialect and memref utilities, operation/liveness infrastructure, symbol tables, and arith constants.

## Integration Points
Buffer hoisting and stack promotion derive from `BufferPlacementTransformationBase`. Constant-to-global bufferization uses `getGlobalFor` to materialize tensor constants as memref globals. Symbol helpers update `BufferizationState` symbol tables during IR rewrites.

## Risks
Allocations with multiple or unknown deallocs are skipped. Global reuse matches only initial value and alignment, so memory space handling must remain consistent. Moving globals depends on module-level symbol table ownership.

## Test/build signals
Tests should cover allocation/deallocation pair discovery, liveness-based placement in nested regions, constant global reuse/creation, alignment/memory-space behavior, and symbol removal/insertion through bufferization state.
