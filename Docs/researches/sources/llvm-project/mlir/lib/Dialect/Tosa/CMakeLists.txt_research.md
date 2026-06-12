# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/CMakeLists.txt

## Purpose
This CMake file declares the main TOSA dialect library and the separate TOSA sharding interface implementation library, then includes the TOSA transforms subdirectory.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRTosaDialect ...)` builds core TOSA IR, canonicalizations, target environment support, and utilities.
- `add_mlir_dialect_library(MLIRTosaShardingInterfaceImpl ...)` builds `IR/ShardingInterfaceImpl.cpp`.
- `add_subdirectory(Transforms)` includes pass/transform build rules.
- The main target depends on generated TOSA attributes, ops, interfaces, enums, availability, bytecode, and sharding interface declarations.

## Control Flow
CMake creates `MLIRTosaDialect` from `IR/TosaOps.cpp`, `IR/TosaCanonicalizations.cpp`, `IR/TargetEnv.cpp`, and utility sources, assigns generated dependencies, and links core MLIR/Tensor/Vector/ViewLike/Quant components. It then creates `MLIRTosaShardingInterfaceImpl` with shard and TOSA dependencies, and finally descends into the `Transforms` directory.

## Dependencies
The main dialect target links MLIR IR, Dialect, call/control-flow/side-effect interfaces, Quant utilities, Tensor dialect, Vector interfaces, and ViewLike interface. The sharding target links IR, Shard dialect, ShardingInterface, Support, and TOSA dialect.

## Integration Points
Downstream code that uses TOSA ops and folders links `MLIRTosaDialect`. Code that wants sharding interface external models links `MLIRTosaShardingInterfaceImpl`. Transform passes are built through the included subdirectory.

## Risks
Generated dependency lists must stay aligned with TableGen outputs used by TOSA headers and source. Moving sharding models into the main dialect target or adding dependencies without CMake updates can cause link cycles or missing-symbol failures.

## Test/build signals
Primary signals are successful CMake configuration and linking of both TOSA libraries plus TOSA transform targets. Canonicalization, target-env, and sharding tests indirectly validate that the correct sources and dependencies are included.
