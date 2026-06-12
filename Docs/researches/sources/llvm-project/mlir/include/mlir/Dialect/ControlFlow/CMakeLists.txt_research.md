# Research: sources/llvm-project/mlir/include/mlir/Dialect/ControlFlow/CMakeLists.txt

## Purpose
Connects the ControlFlow dialect top-level directory to its IR generation rules.

## Important APIs/Data Structures
The build API is the single `add_subdirectory(IR)` call.

## Control Flow
CMake descends into `ControlFlow/IR`, where the `cf` dialect operations and documentation are generated.

## Dependencies
Depends on the local `IR` subdirectory and the root dialect CMake traversal.

## Integration Points
This file is the integration hook from the root MLIR dialect include build into the ControlFlow dialect.

## Risks
Removing or renaming the entry would drop generated `cf` headers from normal builds.

## Test/Build Signals
CMake configure and generation of `ControlFlowOps` include files/docs are the relevant signals.
