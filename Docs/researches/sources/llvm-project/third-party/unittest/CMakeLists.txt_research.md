# Research: sources/llvm-project/third-party/unittest/CMakeLists.txt

## Purpose
This CMake file builds LLVM's vendored GoogleTest/GoogleMock libraries and their default main library for LLVM unit tests and runtime-library unit tests.

## Important APIs/data structures
It sets `LLVM_SUBPROJECT_TITLE`, chooses `gtest_name` as `llvm_gtest` or `runtimes_gtest`, chooses `gtest_main_src`, defines `GTEST_LLVM_COMPONENTS`, and creates two libraries: `${gtest_name}` and `${gtest_name}_main`. It also creates aliases `default_gtest` and `default_gtest_main`. The helper function `gtest_remove_dylib_from_link_interface(target)` strips `LLVM` from interface link libraries.

## Control flow
The script branches on `LLVM_RUNTIMES_BUILD` to avoid host `LLVMSupport` linkage for runtime builds and to use upstream `gtest_main.cc` when LLVM support is unavailable. It applies platform/warning definitions, configures pthread and RTTI behavior, builds gtest/gmock sources, sets public/private include directories, optionally installs headers, removes unwanted `libLLVM.so` interface linkage, then defines default aliases.

## Dependencies
It depends on LLVM CMake infrastructure, especially `add_llvm_library`, LLVM variables such as `LLVM_INSTALL_GTEST`, `LLVM_ENABLE_THREADS`, `LLVM_LINK_LLVM_DYLIB`, include-dir variables, warning-support variables, and optional `pthread`.

## Integration points
LLVM test targets link against `default_gtest` or `default_gtest_main`. In normal LLVM builds, the main library uses `UnitTestMain/TestMain.cpp` and links `Support`; in runtimes builds, it uses GoogleTest's own main and defines `GTEST_NO_LLVM_SUPPORT=1`.

## Risks
The build behavior changes materially between LLVM and runtimes modes. Accidentally linking runtime tests to host `LLVMSupport` can cross ABI or architecture boundaries. Interface link-library cleanup is necessary when `LLVM_LINK_LLVM_DYLIB` is enabled, so changes around this function can affect static unit-test linking.

## Test/build signals
Signals include successful creation of `llvm_gtest`/`llvm_gtest_main` or `runtimes_gtest`/`runtimes_gtest_main`, working `default_gtest` aliases, and unit tests linking without unintended `LLVM` interface dependency.
