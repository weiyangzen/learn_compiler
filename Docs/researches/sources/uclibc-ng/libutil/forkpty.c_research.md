# Research: sources/uclibc-ng/libutil/forkpty.c

## Purpose
Implements `forkpty()`, creating a pseudo-terminal pair, forking, and making the slave side the controlling terminal in the child.

## Important APIs/Data Structures
- Public API: `int forkpty(int *amaster, char *name, const struct termios *termp, const struct winsize *winp)`.
- Uses `openpty()` and `login_tty()` from libutil.

## Control Flow
The function opens a PTY master/slave pair. On fork failure it returns `-1`; in the child it closes the master, calls `login_tty(slave)`, exits on failure, and returns `0`; in the parent it stores the master fd, closes the slave, and returns the child pid.

## Dependencies
Depends on PTY support, `fork`, `close`, `_exit`, termios/winsize definitions, and libutil's `openpty`/`login_tty`.

## Integration Points
Filtered out by `Makefile.in` for no-MMU or no-PTY configurations. Used by applications that need BSD-compatible PTY session creation.

## Risks
On `fork()` failure, the already-open master/slave fds are not closed in this implementation. Child failure exits with status 1. Correct behavior depends on `login_tty()` setting session/controlling terminal and duplicating stdio.

## Test/Build Signals
PTY-enabled MMU builds should compile this file. Runtime tests should verify parent receives a valid master fd, child stdio attaches to the slave, and fork failure paths do not leak descriptors if fixed.
