# Research: sources/llvm-project/third-party/benchmark/cmake/Modules/FindLLVMNm.cmake

## Purpose

`FindLLVMNm.cmake` locates the LLVM `llvm-nm` symbol-table tool for benchmark builds.

## Important APIs and Data Structures

It defines `LLVMNM_EXECUTABLE` and package result `LLVMNm_FOUND`, plus feature-summary metadata describing the tool.

## Control Flow

CMake calls `find_program()` for `llvm-nm`, validates the variable with `find_package_handle_standard_args()`, and records package properties.

## Dependencies

It depends on CMake find-package helpers and a discoverable `llvm-nm` executable.

## Integration Points

`llvm-toolchain.cmake` uses it to set `CMAKE_NM` when Clang LTO builds should use LLVM binutils.

## Risks

There is no compatibility check between `llvm-nm`, `llvm-ar`, `llvm-ranlib`, and the selected compiler.

## Test and Build Signals

Signals include successful `find_package(LLVMNm REQUIRED)` and build rules using the expected `CMAKE_NM`.
