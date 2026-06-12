# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/IR/ShardBase.td

## Purpose
Defines base dialect metadata, primitive attribute aliases, reduction enum, Sharding type, and grid-axis array attribute for the Shard dialect.

## Important APIs/data structures
- `Shard_Dialect` declares dialect name `shard`, namespace `::mlir::shard`, default parsers/printers, constant materializer, and `arith` dependency.
- `Shard_GridAxis`, `Shard_GridAxesAttr`, and `Shard_ShardShapeAttr` establish compact dense-array attribute forms for grid axes and shard shapes.
- `Shard_ReductionKind` enumerates collective reduction kinds: sum, max, min, product, average, bitwise reductions, and generic.
- `Shard_Sharding` defines the `!shard.sharding` type.
- `Shard_GridAxesArrayAttr` stores arrays of grid-axis arrays and exposes size/iteration helpers.

## Control flow
TableGen emits enum, type, and attribute classes used by generated op definitions and handwritten helpers.

## Dependencies
Depends on MLIR op/type/attribute TableGen bases, builtin type interfaces, common attribute constraints, and enum attribute support.

## Integration points
Imported by `ShardOps.td`; generated declarations are included by `ShardOps.h`. Reduction kinds are used by collective communication ops and simplification patterns.

## Risks
Reduction enum values are serialized/printed and should remain stable. Grid-axis attributes use `int16_t`, so validation must reject out-of-range axes.

## Test/build signals
Parser/printer and verifier tests for `!shard.sharding`, `#shard.axisarray`, and reduction attributes validate generated artifacts.
