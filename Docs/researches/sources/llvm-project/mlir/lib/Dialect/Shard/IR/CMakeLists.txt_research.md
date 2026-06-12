# Research: sources/llvm-project/mlir/lib/Dialect/Shard/IR/CMakeLists.txt

## Purpose
This CMake file defines the Shard dialect IR library `MLIRShardDialect`, which contains the operation, attribute, type, verification, canonicalization, and utility implementations from `ShardOps.cpp`.

## Important APIs/data structures
It uses `add_mlir_dialect_library` with `ShardOps.cpp` as the implementation source. The target depends on `MLIRShardIncGen`, the TableGen-generated declarations for Shard ops, attributes, types, and enums.

## Control Flow
CMake creates the dialect target, adds `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Shard` as an additional header directory, records the generated-code dependency, and links required public libraries.

## Dependencies
The target links Arith, DialectUtils, IR, Support, ViewLikeInterface, and DestinationStyleOpInterface. These reflect the dialect's constant materialization, type and shape utilities, operation interfaces, and custom verification logic.

## Integration Points
`MLIRShardDialect` is consumed by the Shard interface and transform libraries, as well as by any MLIR tool that parses, verifies, canonicalizes, or lowers Shard dialect IR.

## Risks
If new op methods in `ShardOps.cpp` start using additional dialects or interfaces, this file must be updated or downstream link failures can occur. The generated dependency must also stay aligned with the TableGen target name.

## Test/build signals
Successful compilation of `MLIRShardDialect` verifies that generated Shard includes and linked interfaces are available. Runtime tests should load the dialect in `mlir-opt` and exercise parsing, verification, and canonicalization of Shard ops.
