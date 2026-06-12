# Research: sources/llvm-project/mlir/examples/minimal-opt/mlir-minimal-opt.cpp

## Purpose
Implements the smallest optimizer-style MLIR driver using `MlirOptMain` with no dialects or passes registered by this file.

## Important APIs/Data Structures
`mlir::DialectRegistry`, `mlir::MlirOptMain`, and `mlir::asMainReturnCode`.

## Control Flow
The main function creates an empty registry and hands execution to `MlirOptMain`, which provides core parsing, printing, pass-manager plumbing, bytecode support, and instrumentation.

## Dependencies
Depends on the MLIR opt driver header and linked libraries selected in the minimal-opt CMake file.

## Integration Points
Built as `mlir-minimal-opt`; serves as a reference for the minimum code needed to host MLIR's opt main.

## Risks
Without dialect/pass registration, it is only useful for generic or externally loadable functionality. Input requiring registered dialect parsing may fail.

## Test/Build Signals
Successful build and standard `mlir-opt` style command-line behavior with the limited registered feature set.
