# Research: sources/uclibc-ng/libc/stdlib/unlockpt.c

## Purpose

`sources/uclibc-ng/libc/stdlib/unlockpt.c` implements `unlockpt`, releasing the slave side of a Unix98 pseudo-terminal.

## Important APIs and Data Structures

Important APIs are `unlockpt`, `ioctl`, `TIOCSPTLCK`, `and errno`.

## Control Flow

The function clears the PTY lock with `ioctl` when the platform exposes `TIOCSPTLCK`; otherwise the fallback path returns success or an appropriate compatibility result according to the guards.

## Dependencies

Direct dependencies: `<errno.h>`, `<stdlib.h>`, `<sys/ioctl.h>`, `<termios.h>`

## Integration Points

It integrates with the PTY setup sequence `posix_openpt`/`grantpt`/`unlockpt`/`ptsname`.

## Risks

Risks include platform-specific ioctl absence, incorrect errno propagation, and treating invalid file descriptors as success.

## Test and Build Signals

Signals are PTY lifecycle tests and invalid-fd error tests.
