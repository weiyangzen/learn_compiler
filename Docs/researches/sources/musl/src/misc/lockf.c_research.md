# Research: sources/musl/src/misc/lockf.c

## Purpose
- Implements musl's `lockf` support for advisory file locking wrapper.
- Source shape: `.c` file with 30 lines and 545 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `lockf`.
- Named structures referenced or defined: `struct flock`.
- Direct includes: `unistd.h`, `fcntl.h`, `errno.h`.

## Control flow
- The routine implements a small POSIX/libc utility entry point, with argument checks and direct updates to output buffers, globals, or errno-visible state.
- Detected flow features: conditional branches, switch dispatch, errno updates.
- Notable calls or callees in the body: `fcntl`, `getpid`.

## Dependencies
- `unistd.h` provides the public POSIX/C interfaces and constants referenced here.
- `fcntl.h` provides the public POSIX/C interfaces and constants referenced here.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- Body-level dependencies/calls detected: `fcntl`, `getpid`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `lockf`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
