# Research: sources/llvm-project/runtimes/cmake/Modules/WarningFlags.cmake

## Purpose

`WarningFlags.cmake` defines a helper for applying a consistent warning policy to C++ runtime targets.

## Important APIs and Data Structures

The main API is `cxx_add_warning_flags(target enable_werror enable_pedantic)`. It uses `target_add_compile_flags_if_supported()` from `HandleFlags.cmake` and checks compiler identities such as MSVC, Clang, GNU, and `LIBCXX_TARGETING_CLANG_CL`.

## Control Flow

The function adds a private config definition, applies broad warning flags, layers compiler-specific suppressions or stricter checks, conditionally enables `-Werror`/`-WX` or `-Wno-error`, and optionally adds `-pedantic`.

## Dependencies

It depends on `HandleFlags.cmake`, CMake target compile options/definitions, and CMake compiler identification variables.

## Integration Points

Runtime libraries call this helper to keep warning behavior consistent across libc++, libc++abi, and other C++ runtime code.

## Risks

Warning availability varies by compiler and version. Suppressions can hide real issues, while `enable_werror` can break builds when new warnings appear.

## Test and Build Signals

Signals include successful builds on Clang, clang-cl, GCC, and MSVC-style toolchains with expected warnings treated as errors only when requested.
