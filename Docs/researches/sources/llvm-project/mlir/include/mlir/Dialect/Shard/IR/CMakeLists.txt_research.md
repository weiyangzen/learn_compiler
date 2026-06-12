# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/IR/CMakeLists.txt

## Purpose
Configures TableGen generation for Shard dialect declarations, attributes, enums, types, ops, and dialect include targets.

## Important APIs/data structures
- Generates `ShardDialect.{h,cpp}.inc` from `ShardOps.td`.
- Generates attribute, enum, and type includes from `ShardBase.td`.
- Generates operation declaration/definition includes from `ShardOps.td`.
- Creates `MLIRShardIncGen`.

## Control flow
CMake switches `LLVM_TARGET_DEFINITIONS` between `ShardOps.td` and `ShardBase.td` to emit different generated artifacts.

## Dependencies
Depends on MLIR TableGen macros and the Shard TableGen files in the same directory.

## Integration points
Generated files are consumed by `ShardDialect.h`, `ShardOps.h`, and Shard dialect implementation files.

## Risks
The repeated `set(LLVM_TARGET_DEFINITIONS ...)` blocks must stay aligned with generated output kinds. Include filenames must match the generated names included by headers.

## Test/build signals
Successful generation of dialect, attr, enum, type, and op `.inc` files validates the file. Compiling `ShardOps.h` is the downstream signal.
