# Research: sources/uclibc-ng/libc/pwd_grp/lckpwdf.c

## Purpose

`lckpwdf.c` implements password-file locking APIs `lckpwdf` and `ulckpwdf`, adapted from glibc. It coordinates process-level exclusive access to the password database file.

## Important APIs and Data Structures

Important APIs are `lckpwdf`, `ulckpwdf`, `and the local noop_handler for SIGALRM. Important state includes static lock_fd`, `mylock`, `struct flock`, `saved signal masks/actions`, `and the TIMEOUT` constant set to 15 seconds.

## Control Flow

`lckpwdf` rejects recursive locks in the same process, takes the mutex, opens `_PATH_PASSWD` write-only with close-on-exec, installs a temporary alarm handler, unblocks `SIGALRM`, starts a timeout, and waits for an advisory write lock with `fcntl(F_SETLKW)`. It restores the alarm state and signal mask before returning. `ulckpwdf` closes the descriptor and resets `lock_fd`.

## Dependencies

Dependencies include `<fcntl.h>`, `<signal.h>`, `<unistd.h>`, `<sys/file.h>`, `<paths.h>`, `<shadow.h>`, and uClibc mutex helpers. It relies on advisory file locking and process signal handling.

## Integration Points

This file integrates shadow/password maintenance tools with libc-provided lock helpers. It is built only when shadow support includes `lckpwdf.c` in `Makefile.in`.

## Risks

Risks include global process state, interaction with application `SIGALRM` usage, lock timeout behavior, and using `_PATH_PASSWD` as the lock target. Signal restoration must be correct to avoid surprising callers.

## Test and Build Signals

Build signals are `UCLIBC_HAS_SHADOW` builds. Test signals should cover successful lock/unlock, second lock failure in one process, contention timeout, close-on-exec behavior, and preservation of previous `SIGALRM` handling.
