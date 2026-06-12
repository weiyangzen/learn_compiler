# Research: sources/llvm-project/third-party/benchmark/include/benchmark/export.h

## Purpose
Provides symbol visibility and deprecation macros used by the benchmark library when building or consuming shared libraries.

## Important APIs/Data Structures
Defines `BENCHMARK_EXPORT`, `BENCHMARK_NO_EXPORT`, `BENCHMARK_DEPRECATED`, `BENCHMARK_DEPRECATED_EXPORT`, and `BENCHMARK_DEPRECATED_NO_EXPORT`, using platform attributes such as `__declspec(dllexport)`, `__declspec(dllimport)`, and GCC-style visibility.

## Control Flow
There is no runtime flow. Preprocessor decisions select export/import attributes based on `_WIN32`, `BENCHMARK_STATIC_DEFINE`, and `benchmark_EXPORTS`.

## Dependencies
Depends only on compiler and platform predefined macros plus build-system definitions. It is included by `benchmark.h`, internal headers that export functions, and generated/installed headers.

## Integration Points
CMake sets target properties and compile definitions that determine whether `benchmark_EXPORTS` or `BENCHMARK_STATIC_DEFINE` is visible. Public APIs in `benchmark.h`, `commandlineflags.h`, and `check.h` use these macros for cross-library symbol availability.

## Risks
Incorrect build definitions can invert import/export behavior on Windows or hide APIs on ELF platforms. The non-Windows branch defines `DEPRECATE_ATTR`, while the Windows branch defines `DEPRECATED_ATTR`; the later `BENCHMARK_DEPRECATED` macro references `DEPRECATE_ATTR`, so Windows behavior depends on whether this typo/path is tolerated by current compilers or overridden elsewhere.

## Test/Build Signals
Signals are successful shared-library builds on Windows and ELF platforms, static-library builds with `BENCHMARK_STATIC_DEFINE`, and downstream projects linking to exported benchmark APIs without unresolved symbols or visibility warnings.
