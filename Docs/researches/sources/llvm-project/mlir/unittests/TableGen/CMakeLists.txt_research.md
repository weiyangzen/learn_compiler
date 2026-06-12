# Research: sources/llvm-project/mlir/unittests/TableGen/CMakeLists.txt

## Purpose
This CMake file defines TableGen-generated headers and the `MLIRTableGenTests` target for MLIR TableGen support tests.

## Important APIs and Data Structures
`mlir_tablegen`, `add_public_tablegen_target`, `add_mlir_unittest`, `add_dependencies`, and `target_link_libraries`.

## Control Flow
CMake sets `LLVM_TARGET_DEFINITIONS` to `enums.td` and `passes.td`, generates `.h.inc` and `.cpp.inc` files, registers public generation targets, builds four test sources, adds dependencies on generated include targets, and links TableGen/IR/test dialect libraries.

## Dependencies
Depends on LLVM TableGen, MLIR TableGen, MLIR IR, MLIR test dialect, and generated enum/pass include files.

## Integration Points
This file is the build bridge between TableGen definitions and C++ tests that include generated code.

## Risks
Incorrect generation dependencies can cause parallel build races where tests compile before `.inc` files exist. Wrong target definitions can generate stale or mismatched headers.

## Test and Build Signals
Successful generation of enum/pass inc files plus a passing `MLIRTableGenTests` target are the main signals.
