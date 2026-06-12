# Research: sources/llvm-project/mlir/test/lib/Analysis/CMakeLists.txt

## Purpose

Builds the `MLIRTestAnalysis` support library for MLIR analysis regression passes.

## Important APIs and Data Structures

Defines `add_mlir_library(MLIRTestAnalysis ...)`, excludes it from `libMLIR.so`, links analysis/dialect/pass libraries, and adds private include paths for the test dialect.

## Control Flow

CMake collects the listed analysis and data-flow test source files into one test-only library, links required MLIR components, and exposes generated/source test dialect headers privately.

## Dependencies

Depends on CMake MLIR helper macros, `MLIRTestDialect`, affine/arith/memref/function-interface/pass/analysis libraries, and the listed C++ test sources.

## Integration Points

Included from `mlir/test/lib/CMakeLists.txt`; provides pass registrations used by `mlir-opt` test binaries.

## Risks

Missing a source file prevents pass registration from linking; missing libraries surface as unresolved symbols or unavailable dialects. The library must remain excluded from production `libMLIR.so`.

## Test and Build Signals

Build signal is successful compilation/linking of `MLIRTestAnalysis`.
