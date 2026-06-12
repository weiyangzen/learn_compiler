# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/CMakeLists.txt

## Purpose

This CMake file wires the Index dialect include directory into the MLIR TableGen build. Its only direct action is to add the `IR` subdirectory, where the dialect records, enum definitions, attributes, operations, and docs are generated.

## Important APIs and Data Structures

- `add_subdirectory(IR)` delegates all Index dialect include generation to `include/mlir/Dialect/Index/IR/CMakeLists.txt`.

## Control Flow

During CMake configuration, this file is visited as the dialect include root. It immediately descends into `IR`, allowing the more specific build file to set `LLVM_TARGET_DEFINITIONS`, run `mlir_tablegen`, and register dialect documentation targets.

## Dependencies

The file depends on the MLIR CMake dialect layout convention that per-dialect IR definitions live under an `IR` subdirectory. It has no direct TableGen dependency itself.

## Integration Points

This file is the parent entry for Index dialect include generation. Any build target that adds all MLIR dialect include directories relies on this file to expose the nested Index IR generation rules.

## Risks

The file is intentionally minimal. Removing or renaming `add_subdirectory(IR)` would disconnect all generated Index dialect headers and docs from the build. Adding unrelated generation here would diverge from the local convention used by the dialect.

## Test and Build Signals

Build signals include CMake successfully entering the `IR` subdirectory and generating Index dialect include fragments. A broken file would show up as missing `IndexOpsDialect.h.inc`, `IndexEnums.h.inc`, or `IndexAttrs.h.inc` during downstream compilation.
