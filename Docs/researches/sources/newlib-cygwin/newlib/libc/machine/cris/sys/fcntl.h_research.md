# Research: sources/newlib-cygwin/newlib/libc/machine/cris/sys/fcntl.h

## Purpose
Defines CRIS/Linux-compatible open and fcntl flags, lock structures, and function prototypes.

## Important APIs/Data Structures
Important APIs include `O_*`, `F_*`, `LOCK_*`, `FD_CLOEXEC`, `struct flock`, optional `struct eflock`, and prototypes for `open`, `creat`, `fcntl`, plus `_open`/`_fcntl` under `_LIBC`.

## Control Flow
There is no runtime flow; the header maps public flags to kernel-compatible bit values and declares interfaces.

## Dependencies
Depends on `_ansi.h`, `<sys/types.h>`, `<sys/stat.h>`, POSIX visibility macros, and CRIS Linux syscall flag values.

## Integration Points
Included by CRIS applications and libc syscall wrappers so user flags match kernel expectations.

## Risks
Risks include duplicate `FD_CLOEXEC` definitions, drift from generic newlib or Linux CRIS values, and structure layout incompatibility with kernel fcntl locking.

## Test/Build Signals
Header compile tests and CRIS syscall tests for open modes, nonblocking flags, and file locks are the main signals.
