# Research: sources/llvm-project/mlir/test/lib/Reducer/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTestReducer` library containing reducer test pass support.

## Important APIs/Data Structures
- `add_mlir_library(MLIRTestReducer MLIRTestReducer.cpp ...)` declares the target.
- `EXCLUDE_FROM_LIBMLIR` marks it test-only.
- `ADDITIONAL_HEADER_DIRS` points at MLIR IR headers.
- `LINK_COMPONENTS Core` adds the LLVM core component.

## Control Flow
CMake creates the reducer test library and links the MLIR IR, pass, and support libraries required by `MLIRTestReducer.cpp`.

## Dependencies
The target links `MLIRIR`, `MLIRPass`, `MLIRSupport`, and LLVM `Core`.

## Integration Points
The target plugs reducer test helpers into the MLIR test build without adding them to production `libMLIR`.

## Risks
The target contains only one source file, so missing dependencies surface directly as compile or link failures. Keeping it excluded from production libraries is important because it is test infrastructure.

## Test/Build Signals
Signals include successful `MLIRTestReducer` build and reducer tests linking against the generated test support library.
