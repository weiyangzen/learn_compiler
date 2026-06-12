# Research: sources/musl/src/misc/wordexp.c

## Purpose
- Implements musl's `wordexp` support for perform shell-like word expansion.
- Source shape: `.c` file with 187 lines and 3191 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `reap`, `getword`, `getdelim`, `do_wordexp`, `wordexp`, `wordfree`.
- Direct includes: `wordexp.h`, `unistd.h`, `stdio.h`, `string.h`, `limits.h`, `stdint.h`, `stdlib.h`, `sys/wait.h`, `signal.h`, `errno.h`, `fcntl.h`, `pthread_impl.h`.

## Control flow
- The routine implements a small POSIX/libc utility entry point, with argument checks and direct updates to output buffers, globals, or errno-visible state.
- Detected flow features: conditional branches, for-loops, while-loops, switch dispatch, goto-based error or loop exits, errno updates.
- Notable calls or callees in the body: `waitpid`, `pipe2`, `__block_all_sigs`, `fork`, `__restore_sigs`, `close`, `fcntl`, `dup2`, `execl`, `_exit`, `fdopen`, `kill`, `free`, `feof`, `fclose`, `realloc`.

## Dependencies
- `wordexp.h` is included directly by this source.
- `unistd.h` provides the public POSIX/C interfaces and constants referenced here.
- `stdio.h` is included directly by this source.
- `string.h` provides the public POSIX/C interfaces and constants referenced here.
- `limits.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `sys/wait.h` is included directly by this source.
- `signal.h` is included directly by this source.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `fcntl.h` provides the public POSIX/C interfaces and constants referenced here.
- `pthread_impl.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `waitpid`, `pipe2`, `__block_all_sigs`, `fork`, `__restore_sigs`, `close`, `fcntl`, `dup2`, `execl`, `_exit`, `fdopen`, `kill`, `free`, `feof`, `fclose`, `realloc`, `calloc`, `pthread_setcancelstate`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `reap`, `getword`, `getdelim`, `do_wordexp`, `wordexp`, `wordfree`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
