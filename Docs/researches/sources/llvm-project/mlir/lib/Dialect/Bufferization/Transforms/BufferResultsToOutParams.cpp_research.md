# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/BufferResultsToOutParams.cpp

## Purpose
Converts memref function results into out-parameter arguments and rewrites returns/calls accordingly.

## Important APIs/data structures
Public API is `promoteBufferResultsToOutParams(ModuleOp, const BufferResultsToOutParamsOpts &)`. Helpers include `hasFullyDynamicLayoutMap`, `hasStaticIdentityLayout`, `getDynamicSize`, `mapDynamicSizeAtCaller`, `updateFuncOp`, `updateReturnOps`, and `updateCalls`. The pass class is `BufferResultsToOutParamsPass`.

## Control Flow
For each selected non-external function, `updateFuncOp` appends memref result types as new arguments, transfers result attributes to those args, optionally marks them with `bufferize.result`, erases memref results, and adds entry block arguments. Return ops either copy memref return values into out params or hoist allocation results by replacing uses with the out param. Dynamic shape sources are recorded for caller-side allocation. Calls allocate temporary out-param buffers, map dynamic sizes from callee arguments to caller operands, append out params to call operands, rebuild the call with only non-memref results, and replace old uses.

## Dependencies
Uses AllocationOpInterface, generated pass definitions, Func, MemRef, module symbol tables, and configurable allocation/memcpy callbacks.

## Integration Points
Useful after bufferization when a calling convention should avoid memref returns. It interacts with public-function filtering, result attributes, and allocation hoisting options.

## Risks
Only static identity and fully dynamic layouts are supported for generated out params. Dynamically shaped results require recoverable shape source mapping from function arguments. Public or external functions are skipped unless options allow modification.

## Test/build signals
Tests should cover static and dynamic memref results, layout rejection, call rewriting, result attribute transfer, public/external filtering, hoisted static/dynamic allocs, and failure when dynamic sizes cannot be mapped.
