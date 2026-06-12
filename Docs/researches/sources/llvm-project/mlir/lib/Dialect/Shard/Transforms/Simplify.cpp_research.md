# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Transforms/Simplify.cpp

## Purpose
This file implements Shard dialect simplification and folding patterns. It removes redundant collective pairs, folds static grid shape queries, and delegates all-reduce endomorphism simplifications for arithmetic operations.

## Important APIs/data structures
`haveSameGridAndGridAxes` compares collective group identity. `foldAllGatherAllSlice` handles the common cancellation logic for `all_gather(all_slice(x))` and `all_slice(all_gather(x))`. `GridShapeFolder` is a rewrite pattern that uses `SymbolTableCollection` to resolve a `shard.grid` and replace statically known `shard.grid_shape` results with `arith.constant`, preserving dynamic axes with a smaller `shard.grid_shape`. `AllReduceAllSliceSimplification` rewrites `all_slice(all_reduce(x))` to `reduce_scatter(x)`.

Public population helpers are `populateSimplifyPatterns` and `populateFoldingPatterns`. The pass wrapper is `ShardSimplifyPass`.

## Control Flow
The pass builds a rewrite set, populates all simplify and folding patterns, then runs `applyPatternsGreedily`. Simplification first registers all-reduce endomorphism patterns for arithmetic add/min/max operations, then adds collective pair simplifications, then adds grid-shape folding.

## Dependencies
The file depends on Shard simplify headers, `TransformsDetail.h`, Arith, Shard dialect and ops, pass declarations, builtin type interfaces, pattern rewriting, symbol tables, greedy rewriting, and LLVM utilities.

## Integration Points
This pass optimizes IR before or after sharding propagation/partitioning. `GridShapeFolder` is also exposed through `populateFoldingPatterns` so other passes can fold grid shape queries while sharing a symbol-table cache.

## Risks
Collective cancellation is only valid when grid, grid axes, and tensor axes match exactly. `GridShapeFolder` cannot use a normal fold method because it depends on symbol resolution; stale symbol-table caches would be incorrect if a pass mutates grid symbols while reusing the same collection. The all-reduce/all-slice rewrite assumes the result type from `all_slice` is valid for `reduce_scatter`.

## Test/build signals
Tests should check grid_shape folding with static, dynamic, and mixed grid axes; cancellation of gather/slice in both orders; no rewrite for mismatched axes/grids; all_reduce plus all_slice conversion to reduce_scatter; and greedy cleanup. Build depends on generated `ShardSimplifyBase`.
