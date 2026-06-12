# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/IR/ShardDialect.h

## Purpose
Public C++ wrapper for the generated Shard dialect declaration.

## Important APIs/data structures
- Includes `mlir/IR/Dialect.h`.
- Includes generated `ShardDialect.h.inc`.

## Control flow
No runtime control flow is declared here; including the header makes dialect registration/declaration types available.

## Dependencies
Depends on generated Shard dialect include output from `ShardOps.td`.

## Integration points
Used by Shard dialect implementation, tools, and any code registering/loading the Shard dialect.

## Risks
The generated include must exist and match the CMake-generated filename.

## Test/build signals
Compilation of Shard dialect libraries and registration code validates the header.
