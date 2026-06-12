# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/IR/ShardOps.td

## Purpose
Defines Shard dialect operations for device grids, sharding annotations, shape/index queries, collective communication, and halo exchange/update behavior.

## Important APIs/data structures
- Grid/index operations: `grid`, `grid_shape`, `process_multi_index`, `process_linear_index`, and `neighbors_linear_indices`.
- Sharding operations: `sharding`, `get_sharding`, `shard_shape`, and `shard`.
- Collective communication base class carries common `grid` and `grid_axes` operands/attributes.
- Collective ops include `all_gather`, `all_reduce`, `all_slice`, `all_to_all`, `broadcast`, `gather`, `recv`, `reduce`, `reduce_scatter`, `scatter`, `send`, `shift`, and `update_halo`.
- Operations use symbol user interfaces, op asm result naming, canonicalizers, and type/rank/shape traits.

## Control flow
The dialect models SPMD communication and annotation flow. `shard.sharding` defines distribution metadata, `shard.shard` attaches it to values or uses, and partitioning transforms replace high-level annotated tensor code with per-device tensor types and collective ops.

## Dependencies
Depends on Shard base definitions, Shape base types, destination-style/infer-type/side-effect interfaces, builtin/common type constraints, op assembly, and symbol interfaces.

## Integration points
Generated op classes are included by `ShardOps.h`. Shard transform passes use these ops to propagate sharding, partition functions, lower process index operations, and simplify collectives.

## Risks
- The semantics distinguish result annotations from operand/user annotations; misuse can create undefined annotation states.
- Collective ops have shape/rank relationships that must be verified, especially for dynamic grid sizes and roots.
- Grid symbol references and axis lists need strict verification to avoid invalid SPMD lowering.
- Some communication result values are undefined on non-root devices; downstream passes must respect that.

## Test/build signals
Parser/printer, verifier, and canonicalizer tests should cover all grid, sharding, and collective ops; invalid axes/roots; static and dynamic root lists; halo/shard-offset exclusivity; and partitioning examples that lower annotations to collectives.
