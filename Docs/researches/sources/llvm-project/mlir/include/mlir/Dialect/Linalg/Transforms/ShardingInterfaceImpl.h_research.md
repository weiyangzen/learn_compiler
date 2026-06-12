# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/ShardingInterfaceImpl.h

## Purpose
This header declares registration for Linalg external models of a sharding interface.

## Important APIs/Data Structures
The key API is `mlir::linalg::registerShardingInterfaceExternalModels(DialectRegistry &registry)`. It forward-declares `DialectRegistry`.

## Control Flow
During compiler setup, callers register the external models so sharding-aware analyses or transforms can query Linalg ops through the sharding interface.

## Dependencies
The header is minimal and relies on implementation files for concrete model definitions. It is conceptually tied to sharding/distribution interfaces and Linalg structured op semantics.

## Integration Points
This registration integrates Linalg operations with sharding transformations and distributed tensor workflows. It may also interact with tiling and loop distribution transforms that need per-dimension sharding semantics.

## Risks
Sharding semantics must align with Linalg indexing maps and iterator types. Incorrect models can distribute data or computation incorrectly. The include guard name contains duplicated `SHARD` wording, so future edits should avoid introducing mismatched guard changes.

## Test/Build Signals
Compilation verifies the declaration. Functional tests should register the models and exercise sharding queries on elementwise, reduction, and contraction-style Linalg ops with representative indexing maps.
