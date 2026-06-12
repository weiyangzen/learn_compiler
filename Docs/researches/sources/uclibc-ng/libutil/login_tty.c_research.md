# Research: sources/uclibc-ng/libutil/login_tty.c

## Purpose
Implements `login_tty()`, making an open terminal fd the controlling terminal and attaching it to stdin, stdout, and stderr.

## Important APIs/Data Structures
- Public API: `int login_tty(int fd)` with `libutil_hidden_def(login_tty)` for internal symbol visibility.
- Uses `setsid()`, `ioctl(TIOCSCTTY)`, and `dup2()`.

## Control Flow
Creates a new session, attempts to set the fd as controlling tty with `TIOCSCTTY` when available, falls back to reopening by tty name otherwise, duplicates the fd to descriptors 0, 1, and 2, closes it if greater than 2, and returns 0 on success or -1 on controlling-tty ioctl failure.

## Dependencies
Depends on terminal ioctl support, file descriptor operations, `<utmp.h>` for visibility macros, and platform `TIOCSCTTY` availability.

## Integration Points
Used by `forkpty()` child setup and exported as a libutil compatibility API.

## Risks
`dup2()` failures are ignored, so descriptor setup can silently fail. The fallback path does not validate reopening success robustly. `setsid()` failure is ignored, matching historical behavior but limiting diagnostics.

## Test/Build Signals
PTY/session tests should verify controlling terminal assignment and fd duplication. Static/shared symbol visibility should include the public API and hidden internal alias.
