# Research: sources/musl/src/misc/getopt_long.c

## Purpose
- Implements musl's `getopt_long` support for parse long and short command-line options.
- Source shape: `.c` file with 148 lines and 3793 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `permute`, `__getopt_long`, `__getopt_long_core`, `getopt_long`, `getopt_long_only`.
- Top-level data/declarations: `__optreset`.
- Important macros/constants visible in the file: `_GNU_SOURCE`.
- Named structures referenced or defined: `struct option`.
- Direct includes: `stddef.h`, `stdlib.h`, `limits.h`, `getopt.h`, `stdio.h`, `string.h`, `stdio_impl.h`.

## Control flow
- The routine implements a small POSIX/libc utility entry point, with argument checks and direct updates to output buffers, globals, or errno-visible state.
- Detected flow features: conditional branches, for-loops, while-loops.
- Notable calls or callees in the body: `mblen`, `__getopt_msg`, `strlen`, `getopt`.

## Dependencies
- `stddef.h` is included directly by this source.
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `limits.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `getopt.h` is included directly by this source.
- `stdio.h` is included directly by this source.
- `string.h` provides the public POSIX/C interfaces and constants referenced here.
- `stdio_impl.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `mblen`, `__getopt_msg`, `strlen`, `getopt`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `permute`, `__getopt_long`, `__getopt_long_core`, `getopt_long`, `getopt_long_only`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
