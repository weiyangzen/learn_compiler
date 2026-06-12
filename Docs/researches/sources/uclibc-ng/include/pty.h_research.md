# Research: sources/uclibc-ng/include/pty.h

## Purpose

`pty.h` declares BSD-style pseudo-terminal helper functions for opening a master/slave pair or forking a child attached to a new pty.

## Important APIs and Data Structures

The public APIs are `openpty(int *amaster, int *aslave, char *name, const struct termios *termp, const struct winsize *winp)` and `forkpty(int *amaster, char *name, const struct termios *termp, const struct winsize *winp)`.

## Control Flow

The header has only declarations. Runtime flow is in libc/libutil implementations: allocate a pty, apply terminal settings/window size, and optionally fork with the slave as controlling terminal.

## Dependencies

Dependencies are `<features.h>`, `<termios.h>`, `and <sys/ioctl.h> for terminal attributes and struct winsize`.

## Integration Points

It integrates with shells, terminal emulators, login tools, test harnesses, and programs that need a child process behind a pseudo-terminal.

## Risks

Risks include optional pty support in uClibc-ng builds, platform differences in pty naming, and cancellation/fork interactions in multithreaded programs.

## Test and Build Signals

Signals are compile tests for `openpty`/`forkpty` consumers and runtime smoke tests that create a pty pair on targets with `/dev/pts` configured.
