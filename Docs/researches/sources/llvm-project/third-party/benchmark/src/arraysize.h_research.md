# Research: sources/llvm-project/third-party/benchmark/src/arraysize.h

## Purpose
Provides a compile-time `arraysize(array)` macro for determining the number of elements in a C-style array while rejecting pointer arguments through template matching.

## Important APIs/Data Structures
Defines template declarations `ArraySizeHelper(T (&array)[N])` and, outside MSVC, `ArraySizeHelper(const T (&array)[N])`, plus the `arraysize` macro.

## Control Flow
There is no runtime flow. `arraysize` uses `sizeof` on the helper function's return type, so the helper is never called or defined.

## Dependencies
Depends on `internal_macros.h` and C++ template type deduction. MSVC has a specialized branch to avoid overload ambiguity.

## Integration Points
Internal source files can use this macro for fixed arrays, especially platform tables or formatting constants, without depending on external utility libraries.

## Risks
The macro only works for actual arrays visible at the call site; pointers, decayed arrays, and some template forwarding contexts will fail to compile. Because the result type is `char[N]`, very large arrays are still represented only at compile time.

## Test/Build Signals
Signals include successful compilation where `arraysize` is used, compile failures for pointer misuse, and compatibility across GCC/Clang/MSVC.
