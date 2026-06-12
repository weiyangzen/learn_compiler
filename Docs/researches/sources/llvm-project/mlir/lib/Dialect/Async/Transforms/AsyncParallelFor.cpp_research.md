# Research: sources/llvm-project/mlir/lib/Dialect/Async/Transforms/AsyncParallelFor.cpp

## Purpose

`AsyncParallelFor.cpp` rewrites `scf.parallel` operations without reductions into block-based work executed through `async.execute` and helper functions. It can dispatch work through recursive async splitting or a sequential loop that launches async tasks.

## Important APIs/data structures

- `AsyncParallelForPass` is the generated pass implementation.
- `mlir::async::populateAsyncParallelForPatterns` registers `AsyncParallelForRewrite`.
- `AsyncParallelForRewrite` stores dispatch mode, worker-thread count policy, and a callback for minimum task size computation.
- `ParallelComputeFunctionType`, `ParallelComputeFunctionArgs`, `ParallelComputeFunctionBounds`, and `ParallelComputeFunction` describe generated helper function ABI, static bounds, captures, and loop metadata.
- Key helpers include `delinearize`, `getParallelComputeFunctionType`, `createParallelComputeFunction`, `createAsyncDispatchFunction`, `doAsyncDispatch`, and `doSequentialDispatch`.

## Control Flow

The rewrite rejects `scf.parallel` with reductions. It computes minimum task size, clones constants into the parallel region, computes per-dimension trip counts and flattened total trip count, and wraps dispatch in an `scf.if` that does nothing for zero iterations.

For nonzero work, it computes static bound metadata and an oversharding-adjusted maximum compute block count based on configured or runtime worker-thread count. It chooses a block size bounded by trip count and minimum task size, builds a private parallel compute function that maps a block index and size back to multidimensional loop coordinates, clones the original body into an `scf.for` nest, and dispatches blocks. Async dispatch builds a recursive private dispatch function that splits ranges and uses `async.execute` plus `async.add_to_group`; sequential dispatch launches blocks from an `scf.for`. Both execute block zero synchronously and wait on an async group for the rest.

## Dependencies

The file depends on Async passes and transforms, Async IR, Arith, Func, SCF, pattern rewriting, region utilities, IR mapping, matchers, and LLVM small-vector helpers.

## Integration Points

This pass connects structured parallel loops to the Async dialect. Later Async runtime lowering and reference-counting passes consume the generated `async.execute`, groups, awaits, helper function calls, and runtime worker-thread query.

## Risks

The rewrite does not support reductions. Generated helper functions capture values used above the region; incorrect capture ordering or mapping would change semantics. Block size heuristics affect parallelism and overhead, and block-aligned inner-loop optimization depends on static trip-count detection. Recursive dispatch creates additional call graph structure that later passes must lower. Zero-trip handling is necessary for dynamic shapes and must remain before dispatch.

## Test/build signals

Build signals include successful compilation against Async, SCF, Func, Arith, and rewrite infrastructure. Test signals include conversion of 1-D and multi-D `scf.parallel`, correct capture forwarding, zero-iteration no-op behavior, async and sequential dispatch modes, generated private helper function naming, group await behavior, and rejection or preservation of parallel ops with reductions.
