# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/CMakeLists.txt

## Purpose
Top-level CMake entry for the Shard dialect include tree and generated documentation.

## Important APIs/data structures
- Adds `Interfaces`, `IR`, and `Transforms` subdirectories.
- Generates op and attribute documentation for the `shard` dialect via `add_mlir_doc`.

## Control flow
CMake descends into subdirectories that define generated interfaces, IR, and pass declarations, then configures documentation generation.

## Dependencies
Depends on MLIR CMake documentation macros and Shard subdirectory CMake files.

## Integration points
Coordinates generated Shard dialect artifacts used by IR headers, interface headers, transform headers, and docs.

## Risks
Leaving out one subdirectory would produce missing generated includes or pass/interface targets. Documentation target names must match TableGen definitions.

## Test/build signals
Successful configuration and generation of Shard IR/interface/transform targets and docs validates this file.
