# Research: sources/llvm-project/third-party/benchmark/src/internal_macros.h

## Purpose
Centralizes compiler, OS, exception, and attribute detection macros for benchmark internals.

## Important APIs/Data Structures
Defines compiler macros such as `COMPILER_CLANG`, `COMPILER_MSVC`, `COMPILER_GCC`; OS macros such as `BENCHMARK_OS_WINDOWS`, `BENCHMARK_OS_LINUX`, `BENCHMARK_OS_MACOSX`, and others; `BENCHMARK_NORETURN`; `BENCHMARK_HAS_NO_EXCEPTIONS`; and `BENCHMARK_MAYBE_UNUSED`.

## Control Flow
Only preprocessor control flow exists. The header inspects predefined compiler/platform macros, includes Windows or Apple target headers where needed, sets `NOMINMAX`, and emits internal feature macros.

## Dependencies
Depends on `<cstdlib>`, Windows headers on Windows, and `TargetConditionals.h` on Apple platforms.

## Integration Points
Included by platform-sensitive files such as `cycleclock.h`, `colorprint.cc`, `check.h`, `benchmark.cc`, `benchmark_runner.cc`, and build-conditioned code throughout `src`.

## Risks
Incorrect detection changes compiled code paths globally. Including Windows headers from a macro header can affect compile time and macro namespace. New platforms require updating this file and often `cycleclock.h` or linker configuration.

## Test/Build Signals
Signals include successful builds across supported OS/compiler combinations, correct exception-detection behavior, and no macro conflicts in downstream consumers.
