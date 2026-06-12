# Research: sources/llvm-project/mlir/lib/Dialect/Shard/IR/ShardOps.cpp

## Purpose
This file implements the MLIR Shard dialect's runtime behavior: dialect initialization, constant materialization, sharding utilities, grid and sharding verification, shape derivation for sharded tensor types, annotation insertion, operation builders, symbol-use verification, canonicalization hooks, and result naming.

## Important APIs/data structures
`DimensionSize` wraps static/dynamic dimensions and supports dynamic-aware multiplication/division. `getMixedAsValues` materializes static and dynamic mixed shape arrays as SSA values. `ShardDialect::initialize` registers generated ops, attributes, types, and an inliner interface. Core utilities include `getGridAndVerify`, `verifyGridAxes`, `shardShape`, `shardShapedType`, `shardType`, `maybeInsertTargetShardingAnnotation`, and `maybeInsertSourceShardingAnnotation`.

`ShardingOp` builders construct sharding attributes from grid symbols, split axes, halo sizes, and sharded dimension offsets. `Sharding` is a value wrapper around a sharding op and exposes equality helpers for split axes, halos, shard sizes, and full sharding equality. Collective and communication ops implement `verifySymbolUses` to validate grid references, axes, device coordinates, and operand/result shape relationships.

## Control Flow
Dialect initialization registers all generated pieces. Verification for symbol-using ops first resolves the referenced `shard.grid`, validates axes, then performs op-specific checks such as gather/scatter dimension compatibility, all-to-all split/concat shape relations, in-group device bounds, or shift-axis membership. Annotation insertion routines create `shard.sharding` and `shard.shard` ops around operands/results and carefully replace uses for either producer-targeted or user-targeted annotations.

Canonicalization hooks include normalization of `shard.sharding`, folding duplicate `shard.shard` operations, and dropping empty `grid_axes` on collectives. Builders compute result types for ops such as `all_slice` from the input type, grid shape, and selected axes.

## Dependencies
The file depends on Arith, Shard dialect generated declarations, StaticValueUtils, MLIR attributes/types/diagnostics/patterns/view-like interfaces, inlining utilities, and LLVM ADTs. It includes generated dialect, op, attribute, type, and enum implementation files.

## Integration Points
This is the foundation used by Shard transforms and the sharding interface implementation. Transform passes depend on `shardType`, `shardShapedType`, `Sharding` equality/accessors, annotation insertion helpers, and symbol verification behavior. MLIR parsing and verification of `shard.grid`, `shard.sharding`, collectives, and communication ops all land here.

## Risks
Sharding semantics are highly sensitive to static versus dynamic dimension handling. `shardShape` must remain consistent with resharding and partitioning code. Annotation insertion rewrites uses and can create chained `shard.shard` ops; mistakes can change which operation an annotation targets. Several verifier paths assume ranked tensor operands/results and valid grid symbols. Halo and sharded-offset attributes are mutually exclusive and have size invariants that must stay synchronized with split axes.

## Test/build signals
Tests should cover parsing/printing, grid rank and axis verification, invalid duplicate split axes, full replication, static/dynamic shard shape derivation, halo/offset verifier failures, annotation insertion canonicalization, duplicate shard folding, and collective shape checks. Build signals come from `MLIRShardIncGen` and successful linking of `MLIRShardDialect`.
