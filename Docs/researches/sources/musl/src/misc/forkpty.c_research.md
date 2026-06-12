# Research: sources/musl/src/misc/forkpty.c

## Purpose
- Implements musl's `forkpty` support for fork with a new pseudo-terminal controlling terminal.
- Source shape: `.c` file with 57 lines and 1045 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `forkpty`.
- Named structures referenced or defined: `struct termios`, `struct winsize`.
- Direct includes: `pty.h`, `utmp.h`, `unistd.h`, `errno.h`, `fcntl.h`, `sys/wait.h`, `pthread.h`.

## Control flow
- The routine implements a small POSIX/libc utility entry point, with argument checks and direct updates to output buffers, globals, or errno-visible state.
- Detected flow features: conditional branches, goto-based error or loop exits, errno updates.
- Notable calls or callees in the body: `openpty`, `sigfillset`, `pthread_sigmask`, `pthread_setcancelstate`, `pipe2`, `close`, `fork`, `login_tty`, `write`, `_exit`, `read`, `waitpid`.

## Dependencies
- `pty.h` is included directly by this source.
- `utmp.h` is included directly by this source.
- `unistd.h` provides the public POSIX/C interfaces and constants referenced here.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `fcntl.h` provides the public POSIX/C interfaces and constants referenced here.
- `sys/wait.h` is included directly by this source.
- `pthread.h` is included directly by this source.
- Body-level dependencies/calls detected: `openpty`, `sigfillset`, `pthread_sigmask`, `pthread_setcancelstate`, `pipe2`, `close`, `fork`, `login_tty`, `write`, `_exit`, `read`, `waitpid`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `forkpty`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
