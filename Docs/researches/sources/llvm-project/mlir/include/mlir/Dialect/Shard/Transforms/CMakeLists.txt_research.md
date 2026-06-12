# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Transforms/CMakeLists.txt

## Purpose
Configures generated Shard transform pass declarations, C API bindings, and documentation.

## Important APIs/data structures
- Uses `Passes.td` as target definitions.
- Generates pass declaration and C API `.inc` files with prefix `Shard`.
- Adds `MLIRShardPassIncGen` and generated pass docs.

## Control flow
CMake invokes TableGen to convert Shard pass definitions into includes consumed by `Passes.h` and implementation files.

## Dependencies
Depends on MLIR TableGen/CMake macros and Shard `Passes.td`.

## Integration points
Supports Shard propagation, simplification, and partition pass registration.

## Risks
Generated target names and C API prefixes are user-visible through build dependencies and external C APIs.

## Test/build signals
Successful generation of pass includes and docs is the main signal; compiling Shard transform libraries validates integration.
