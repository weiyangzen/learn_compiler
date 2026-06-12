# Research: sources/llvm-project/mlir/test/lib/CMakeLists.txt

## Purpose

Top-level CMake dispatcher for MLIR test support libraries.

## Important APIs and Data Structures

Uses `add_subdirectory` for Analysis, Conversion, Dialect, Interfaces, IR, Pass, Reducer, Rewrite, TableGen, and Transforms test libraries.

## Control Flow

When CMake configures `mlir/test/lib`, this file descends into each test support component directory so their libraries and generated sources are declared.

## Dependencies

Depends on each listed subdirectory containing valid CMake files and targets.

## Integration Points

Connects all MLIR test-only libraries to the build; downstream tools such as `mlir-opt` tests rely on these registrations.

## Risks

Removing or reordering subdirectories can hide whole classes of test passes. Missing subdirectories fail configuration.

## Test and Build Signals

CMake configure/build succeeds and all test support targets are generated.
