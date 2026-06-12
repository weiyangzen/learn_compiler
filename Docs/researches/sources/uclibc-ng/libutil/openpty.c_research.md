# Research: sources/uclibc-ng/libutil/openpty.c

## Purpose
Implements `openpty()`, allocating a PTY master/slave pair and optionally applying terminal attributes/window size.

## Important APIs/Data Structures
- Public API: `int openpty(int *amaster, int *aslave, char *name, const struct termios *termp, const struct winsize *winp)` with `libutil_hidden_def(openpty)`.
- Uses `posix_openpt`, `grantpt`, `unlockpt`, `ptsname_r`, `open`, `tcsetattr`, and `ioctl(TIOCSWINSZ)`.

## Control Flow
Opens a PTY master, grants/unlocks it, resolves the slave path, opens the slave with `O_NOCTTY`, optionally applies termios and window size, stores fds and optional name, and returns 0. On setup failures before slave success, closes the master and returns -1.

## Dependencies
Depends on PTY support and terminal/ioctl headers. Built only when `UCLIBC_HAS_PTY=y`.

## Integration Points
Used directly by applications and by `forkpty()`.

## Risks
Errors from `tcsetattr()` and window-size `ioctl()` are ignored. If later code were added after opening the slave, the current fail path closes only the master. `strcpy(name, buf)` assumes caller-provided storage is large enough.

## Test/Build Signals
Runtime tests should verify master/slave communication, slave path return, optional termios/window application, and failure behavior on systems without PTY support.
