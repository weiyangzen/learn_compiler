# Research: sources/musl/src/misc/getpriority.c

## Purpose
- Implements musl's `getpriority` support for get process priority.
- Source shape: `.c` file with 9 lines and 180 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `getpriority`.
- Direct includes: `sys/resource.h`, `syscall.h`.

## Control flow
- The main path validates or reshapes public arguments, then delegates to a musl syscall wrapper and returns the kernel result through libc conventions.
- Detected flow features: conditional branches, syscall wrapper use.
- Notable calls or callees in the body: `syscall`.

## Dependencies
- `sys/resource.h` provides the public POSIX/C interfaces and constants referenced here.
- `syscall.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `syscall`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `getpriority`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
