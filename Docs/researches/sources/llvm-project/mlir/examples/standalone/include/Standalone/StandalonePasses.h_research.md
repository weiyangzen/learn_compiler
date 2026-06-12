# Research: sources/llvm-project/mlir/examples/standalone/include/Standalone/StandalonePasses.h

## Purpose
Public C++ header for generated standalone pass declarations and registration.

## Important APIs/Data Structures
Includes `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION` sections from generated `StandalonePasses.h.inc` inside `mlir::standalone`.

## Control Flow
Tablegen emits declarations and registration functions from `StandalonePasses.td`; this header exposes them to tools and plugins.

## Dependencies
Depends on standalone dialect/ops headers, `mlir/Pass/Pass.h`, and generated pass include output.

## Integration Points
Included by `standalone-opt`, plugin registration, and `StandalonePasses.cpp`.

## Risks
Pass names and registration functions are generated; manual references must match `.td` definitions.

## Test/Build Signals
Successful compile of pass implementation and ability to call `mlir::standalone::registerPasses()`.
