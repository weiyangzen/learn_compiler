# Research: sources/musl/src/misc/syscall.c

## Purpose
- Implements musl's `syscall` support for generic variadic syscall entry point.
- Source shape: `.c` file with 21 lines and 429 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `syscall`.
- Important macros/constants visible in the file: `_BSD_SOURCE`.
- Direct includes: `unistd.h`, `syscall.h`, `stdarg.h`.

## Control flow
- The main path validates or reshapes public arguments, then delegates to a musl syscall wrapper and returns the kernel result through libc conventions.
- Detected flow features: syscall wrapper use.
- Notable calls or callees in the body: `va_start`, `va_arg`, `va_end`, `__syscall_ret`, `__syscall`.

## Dependencies
- `unistd.h` provides the public POSIX/C interfaces and constants referenced here.
- `syscall.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- `stdarg.h` is included directly by this source.
- Body-level dependencies/calls detected: `va_start`, `va_arg`, `va_end`, `__syscall_ret`, `__syscall`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `syscall`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
