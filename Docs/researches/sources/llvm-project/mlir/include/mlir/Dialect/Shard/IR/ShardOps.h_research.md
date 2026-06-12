# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/IR/ShardOps.h

## Purpose
Main public C++ header for Shard dialect operations, attributes, enums, types, and helper utilities for sharding calculations.

## Important APIs/data structures
- Type aliases: `GridAxis`, `GridAxesAttr`, `ShardShapeAttr`, and `HaloSizePairAttr`.
- Includes generated Shard enums, attributes, types, and operations.
- `shard::Sharding` is a value wrapper around grid symbol, split axes, static/dynamic halo sizes, and static/dynamic shard offsets.
- Utility APIs retrieve `GridOp`s, detect reduction loops/full replication, compute collective group size, shard/gather dimensions, derive sharded shaped types, insert sharding annotations, and materialize mixed static/dynamic values.

## Control flow
Generated op classes provide operation behavior, while helper functions support passes that inspect or insert sharding annotations. Sharding annotation insertion may add `shard.shard` or resharding operations around operands/results.

## Dependencies
Depends on bytecode, structured op utils, builtin type interfaces, diagnostics, op/pattern/symbol infrastructure, destination-style and infer-type interfaces, side-effect interfaces, LLVM math utilities, and generated Shard `.inc` files.

## Integration points
Consumed by Shard transforms, ShardingInterface implementations, partitioning/simplification code, and external dialects that attach or query sharding.

## Risks
- Several helpers assert invariants such as divisibility when computing shard dimensions.
- `Sharding` equality must account for dynamic values as well as static attributes.
- Symbol lookup for grids can fail if attributes reference missing symbols; `getGrid` asserts while `getGridOrNull` is safe.

## Test/build signals
Tests should cover sharding parser/printer, `Sharding` equality, grid symbol resolution, sharded type derivation for static/dynamic grid shapes, full replication detection, and annotation insertion behavior.
