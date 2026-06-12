# Research: sources/llvm-project/offload/cmake/OpenMPTesting.cmake

## Purpose
This module configures lit-based testing support for the offload runtime and defines a helper for adding offload test suites.

## Important APIs and Data Structures
Important variables include `ENABLE_CHECK_TARGETS`, `OFFLOAD_FILECHECK_EXECUTABLE`, `OFFLOAD_NOT_EXECUTABLE`, `OFFLOAD_DEVICE_INFO_EXECUTABLE`, `OFFLOAD_TBLGEN_EXECUTABLE`, `OMP_KERNEL_REPLAY`, and the `OPENMP_TEST_COMPILER_*` metadata exported to lit. Functions include `update_test_compiler_features`, `set_test_compiler_features`, and `add_offload_testsuite`.

## Control Flow
The module checks for the `FileCheck` target and disables check targets if missing. It sets tool paths and compiler feature strings, then defines `add_offload_testsuite`, which either creates a no-op target when dependencies are missing or registers the suite globally and calls `add_lit_testsuite`.

## Dependencies
It depends on LLVM lit infrastructure, CMake target `FileCheck`, the `not` tool, Clang, and generated/offload runtime tools. It also references `tsan` to expose sanitizer feature availability.

## Integration Points
The top-level offload CMake includes this module, and subdirectories can call `add_offload_testsuite` to register tests into the global `OFFLOAD_LIT_TESTSUITES` and `OFFLOAD_LIT_DEPENDS` properties used by aggregate check targets.

## Risks
If `FileCheck` is absent, test targets exist but only print that dependencies were not found, which can hide missing test coverage in reduced builds. The compiler ID is hard-coded to Clang based on LLVM version rather than probing arbitrary external compilers.

## Test and Build Signals
`ENABLE_CHECK_TARGETS=TRUE`, valid `FileCheck`, and generated compiler feature lists are good configure signals. Runtime validation comes from lit suites added through `add_offload_testsuite`.
