# Research: sources/musl/src/misc/realpath.c

## Purpose
- Implements musl's `realpath` support for canonicalize a pathname.
- Source shape: `.c` file with 156 lines and 3594 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `slash_len`, `realpath`.
- Direct includes: `stdlib.h`, `limits.h`, `errno.h`, `unistd.h`, `string.h`.

## Control flow
- The routine implements a small POSIX/libc utility entry point, with argument checks and direct updates to output buffers, globals, or errno-visible state.
- Detected flow features: conditional branches, for-loops, while-loops, goto-based error or loop exits, errno updates.
- Notable calls or callees in the body: `strnlen`, `memcpy`, `__strchrnul`, `readlink`, `memmove`, `getcwd`, `strlen`, `strdup`.

## Dependencies
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `limits.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `unistd.h` provides the public POSIX/C interfaces and constants referenced here.
- `string.h` provides the public POSIX/C interfaces and constants referenced here.
- Body-level dependencies/calls detected: `strnlen`, `memcpy`, `__strchrnul`, `readlink`, `memmove`, `getcwd`, `strlen`, `strdup`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `slash_len`, `realpath`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.
- String or buffer operations require careful size accounting and NUL termination checks.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
