# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/AsyncRegionRewriter.cpp

## Purpose

`AsyncRegionRewriter.cpp` implements the `GpuAsyncRegionPass`, which rewrites GPU operations in a region so they execute asynchronously and inserts or defers synchronization using GPU and async dialect tokens.

## Important APIs/data structures

- `GpuAsyncRegionPass` is generated from GPU pass definitions and implements `runOnOperation`.
- `ThreadTokenCallback` walks blocks, threads a current `!gpu.async.token` through GPU `AsyncOpInterface` operations, and inserts `gpu.wait` at side-effect boundaries.
- `addExecuteResults(async::ExecuteOp, ValueRange)` clones `async.execute` with additional yielded values.
- `DeferWaitCallback` moves final synchronous `gpu.wait` dependencies out of eligible `async.execute` bodies and onto users.
- `SingleTokenUseCallback` duplicates returned GPU async token values from `async.execute` so each token result has a single use.

## Control Flow

The pass first walks the target operation and converts synchronous GPU async-capable operations into token-threaded async operations. It creates an initial `gpu.wait async` token when needed, adds the current token as a dependency, clones operations to append an async token result when they do not already return one, and inserts synchronous waits before terminators or side-effecting operations. It then walks `async.execute` regions, identifies last synchronous `gpu.wait` operations that can be deferred to execute-token users, rewrites execute results to yield dependencies, and inserts awaits or dependencies in users. Finally, it ensures each GPU token returned from `async.execute` has one use by duplicating yielded token results.

## Dependencies

The file depends on GPU pass definitions, async dialect, func dialect, GPU IR, GPU utilities, builders, IR mapping, side-effect interfaces, and LLVM type switching.

## Integration Points

The pass is used by GPU lowering pipelines, including the XeVM pipeline's pre-GPU phase. It interacts with GPU ops implementing `AsyncOpInterface`, `gpu.wait`, `async.execute`, and `async.await`, preparing IR for asynchronous runtime lowering while preserving side-effect ordering.

## Risks

The pass rejects raw `gpu.launch` and requires it to be replaced by `gpu.launch_func` first. It assumes sequential block semantics and that GPU ops are not already asynchronous in conflicting ways. Wait deferral is limited to single-block `async.execute` regions whose token users are only `async.execute` or `async.await`; control-flow token users are intentionally not handled. Cloning operations with properties and regions must preserve semantics exactly.

## Test/build signals

Build signals are successful compilation of the generated GPU async pass. Test signals include conversion of async-capable GPU ops to token-returning forms, inserted waits before side effects and terminators, failure on `gpu.launch`, deferred waits from eligible `async.execute` bodies, added awaits/dependencies on users, and single-use token results after rewriting.

