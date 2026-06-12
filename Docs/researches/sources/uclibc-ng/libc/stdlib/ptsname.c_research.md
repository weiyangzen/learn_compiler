# Research: sources/uclibc-ng/libc/stdlib/ptsname.c

## Purpose

`sources/uclibc-ng/libc/stdlib/ptsname.c` implements pseudo-terminal slave-name lookup with `ptsname_r` and aliases for `ptsname`.

## Important APIs and Data Structures

Important APIs and data include `ptsname_r`, `ptsname`, `TIOCGPTN`, `_PATH_DEVPTS`, major/minor checks, stat buffers, and path buffers.

## Control Flow

The function validates the master pty, obtains the pty number through ioctl or device-number fallback, formats the slave path, validates it with `stat`, and returns an error code or buffer result.

## Dependencies

Direct dependencies: `<stdio.h>`, `<errno.h>`, `<paths.h>`, `<stdlib.h>`, `<string.h>`, `<sys/ioctl.h>`, `<sys/stat.h>`, `<sys/sysmacros.h>`

## Integration Points

It integrates with Unix98 PTY setup alongside `grantpt` and `unlockpt`.

## Risks

Risks include buffer-size errors, device validation differences across kernels, fallback behavior when `TIOCGPTN` is unavailable, and thread-safety of non-reentrant aliases.

## Test and Build Signals

Signals are PTY integration tests that open a master, call `ptsname_r`, stat the returned path, and exercise short buffers.
