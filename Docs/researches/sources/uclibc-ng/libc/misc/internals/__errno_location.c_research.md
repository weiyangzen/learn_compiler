# Research: sources/uclibc-ng/libc/misc/internals/__errno_location.c

## Purpose
`__errno_location.c` provides the address-returning accessor used to implement thread-aware `errno` references.

## Important APIs/Data Structures
- `int weak_const_function *__errno_location(void)` returns `&errno`.
- When TLS is not enabled, the file undefines the `errno` macro and declares the global `extern int errno`.
- With TLS enabled, `<errno.h>` supplies the TLS-backed `errno` object.

## Control Flow
Callers invoke `__errno_location()` to obtain an lvalue pointer for errno. The function itself is a single return statement; configuration controls whether the referenced object is thread-local or global.

## Dependencies
- `<features.h>` for uClibc feature macros and attributes.
- `<errno.h>` for the errno declaration/macro.
- The listed `errno.c` object that defines storage.
- Configuration symbol `__UCLIBC_HAS_TLS__`.

## Integration Points
- Used by libc code and compiler/libc ABI conventions that need `errno` as a function-backed location.
- Called during startup by `__uClibc_main` to clear errno before entering application `main`.
- Weak/const attributes let the compiler optimize calls while preserving ABI.

## Risks
- Returning the wrong storage class would break per-thread errno or single-threaded global errno.
- The accessor must stay synchronized with `errno.c` TLS/global definitions.
- Because startup calls this through a null-check pattern, symbol visibility and weak behavior matter for static link size.

## Test/Build Signals
- TLS builds should return a per-thread address; non-TLS builds should return the global `errno` address.
- Static and shared builds should resolve `__errno_location` without pulling unrelated pthread objects.
- A simple test can set `errno` through the pointer and observe normal `errno` reads.
