# Research: sources/llvm-project/utils/bazel/llvm-project-overlay/clang/include/clang/Config/config.h

## Purpose
Provides Bazel's manually maintained Clang configuration header for build-independent defaults that CMake normally emits into `clang/Config/config.h`.

## Important APIs/data structures
Defines public configuration macros such as `BUG_REPORT_URL`, `CLANG_DEFAULT_*`, `CLANG_INSTALL_LIBDIR_BASENAME`, `CLANG_HAVE_DLFCN_H`, `CLANG_HAVE_DLADDR`, `ENABLE_X86_RELAX_RELOCATIONS`, analyzer/module toggles, and `CLANG_HAVE_RLIMITS` on non-Windows hosts.

## Control flow
The header is guarded by `CLANG_CONFIG_H` and intentionally emits a preprocessor error on repeated inclusion.  Most content is declarative macros, with one `_WIN32` conditional controlling rlimit availability.

## Dependencies
Consumers include it from Clang code compiled through the Bazel overlay.  Platform-varying values are expected to arrive from Bazel `cc_library` defines rather than this file.

## Integration points
It bridges Clang source expectations with Bazel builds, supplying stable values where CMake-generated headers are absent.

## Risks
Hard-coded defaults can drift from CMake configuration or platform reality.  Because the file errors on multiple inclusion rather than silently guarding, accidental repeated includes can break compilation.

## Test/build signals
The build signal is successful Bazel compilation of Clang targets that include `clang/Config/config.h`; functional signals include correct default driver behavior for linker, runtime, OpenMP runtime, sysroot, and analyzer availability.
