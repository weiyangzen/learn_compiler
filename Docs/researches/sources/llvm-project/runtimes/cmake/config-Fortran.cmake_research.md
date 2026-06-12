# Research: sources/llvm-project/runtimes/cmake/config-Fortran.cmake

## Purpose

`config-Fortran.cmake` detects and configures Fortran support for LLVM runtime builds, especially Flang and intrinsic module handling for `flang-rt` and OpenMP.

## Important APIs and Data Structures

Important outputs are `RUNTIMES_ENABLE_FORTRAN`, `RUNTIMES_FORTRAN_BUILD_DEPS`, `RUNTIMES_ENABLE_FLANG_MODULES`, `RUNTIMES_OUTPUT_RESOURCE_MOD_DIR`, and `RUNTIMES_INSTALL_RESOURCE_MOD_PATH`. It defines `check_fortran_builtins_available()` and `flang_module_target(tgtname [PUBLIC])`.

## Control Flow

The file starts with Fortran disabled and a dummy dependency target. If a Fortran compiler is provided, it applies Flang workarounds for older CMake versions, enables the Fortran language, detects built-in module availability or just-built `flang-rt` modules, chooses whether to install Flang modules into the compiler resource path, and defines target-level module compile options.

## Dependencies

It depends on CMake Fortran language support, `CheckLanguage`, `CheckFortranSourceCompiles`, Flang-specific compiler behavior, `get_toolchain_module_subdir()`, `extend_path()`, and runtime resource directory variables computed by the parent runtimes CMake file.

## Integration Points

It is included by `runtimes/CMakeLists.txt` when `flang-rt` or `openmp` is enabled, and gives Fortran-containing runtimes a common way to build and publish module files.

## Risks

Fortran compiler detection differs across CMake versions. Intrinsic module compatibility is version-sensitive, and public module output directories can conflict if multiple targets write the same module names.

## Test and Build Signals

Signals include clear CMake status messages for enabled/disabled Fortran support, successful intrinsic module smoke checks, generated `.mod` files in the expected resource module directory, and targets depending on `RUNTIMES_FORTRAN_BUILD_DEPS` building in order.
