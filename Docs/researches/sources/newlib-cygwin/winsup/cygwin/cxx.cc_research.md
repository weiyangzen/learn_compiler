# Research: sources/newlib-cygwin/winsup/cygwin/cxx.cc

## Purpose

`cxx.cc` provides internal C++ allocation/deallocation operators and fallback C++ runtime hooks for the Cygwin DLL. These operators are kept separate from user/libstdc++ operators through linker wrapping.

## Important APIs/Data Structures

- Global `operator new`, `operator new[]`, `operator delete`, and `operator delete[]`.
- Sized delete overloads for C++14 compatibility.
- Aligned allocation/deallocation overloads for C++17 compatibility.
- Nothrow allocation/deallocation overloads.
- `__cxa_pure_virtual()` fatal handler.
- `default_cygwin_cxx_malloc`, a `per_process_cxx_malloc` table of fallback function pointers.

## Control Flow

The default scalar `new` uses `calloc(1, size)`, so ordinary internal allocations are zero-initialized. Array `new` delegates to scalar `new`, and delete functions free memory. Nothrow versions follow the same behavior but return `NULL` on allocation failure through `calloc`.

Aligned new uses `posix_memalign` and returns `NULL` on failure. Aligned delete variants free through the matching delete path. Sized delete overloads discard the size and delegate to ordinary delete.

`__cxa_pure_virtual` terminates with `api_fatal`. `default_cygwin_cxx_malloc` collects these operator implementations as last-resort fallbacks until DLL or libstdc++ replacement hooks override them.

## Dependencies

- `winsup.h` and `cygwin-cxx.h` for Cygwin C++ runtime declarations.
- libc allocation functions: `calloc`, `free`, and `posix_memalign`.
- Compiler support for C++14 sized delete and C++17 aligned allocation signatures.
- `api_fatal` for pure virtual calls.

## Integration Points

- Used internally by the Cygwin DLL through wrapped allocation operators.
- Supplies fallback entries to per-process C++ malloc hooks.
- Lets libstdc++ or loaded DLLs override the function table later during process initialization.

## Risks

- Ordinary `new` returns `NULL` rather than throwing, which is suitable for the internal fallback but differs from standard throwing `new` expectations.
- Aligned `new` does not zero memory, unlike the non-aligned internal `calloc` path.
- The function pointer table relies on overload resolution matching the expected `per_process_cxx_malloc` layout.

## Test/Build Signals

- C++ build should verify all overload addresses fit the `per_process_cxx_malloc` initializer.
- Runtime tests should exercise scalar, array, nothrow, sized-delete, and aligned allocation paths.
- Pure virtual call tests in debug harnesses should observe `api_fatal`.
