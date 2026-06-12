# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Transforms/Passes.h

## Purpose
Public header for Shard transform pass declarations and registration.

## Important APIs/data structures
- `TraversalOrder` enum controls sharding propagation traversal: forward, backward, forward-backward, and backward-forward.
- Includes generated pass declarations via `GEN_PASS_DECL`.
- Includes generated registration via `GEN_PASS_REGISTRATION`.

## Control flow
Clients register Shard passes and configure propagation traversal options, which are consumed by generated pass option parsing and implementation code.

## Dependencies
Depends on MLIR pass infrastructure, generated `Passes.h.inc`, and forward declarations for function operations.

## Integration points
Used by Shard transform pipelines for sharding propagation, simplification, and partitioning.

## Risks
Traversal order changes fixed-point behavior and annotation results. Enum string options in `Passes.td` must stay synchronized with this C++ enum.

## Test/build signals
Build validates generated declarations. Pass option tests should ensure all traversal order strings parse and affect propagation as intended.
