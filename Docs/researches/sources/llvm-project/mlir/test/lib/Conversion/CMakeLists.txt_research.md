# Research: sources/llvm-project/mlir/test/lib/Conversion/CMakeLists.txt

## Purpose

CMake dispatcher for MLIR conversion test support libraries.

## Important APIs and Data Structures

Uses `add_subdirectory` for ConvertToSPIRV, FuncToLLVM, MathToVCIX, MemRefToLLVM, and VectorToSPIRV.

## Control Flow

CMake descends into each conversion test support directory and lets those files declare their libraries and dependencies.

## Dependencies

Depends on the listed conversion subdirectories and their CMake targets.

## Integration Points

Part of the MLIR test library build, grouping conversion-specific test passes for use by regression tools.

## Risks

A missing subdirectory or omitted conversion family means its test passes are not built or registered.

## Test and Build Signals

CMake configure/build should include all conversion test library targets.
