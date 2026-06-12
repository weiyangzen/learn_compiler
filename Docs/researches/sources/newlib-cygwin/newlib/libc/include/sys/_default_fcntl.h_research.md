# Research: sources/newlib-cygwin/newlib/libc/include/sys/_default_fcntl.h

## Purpose
This header provides default open/fcntl/flock constants, lock structures, and file-control function prototypes.

## Important APIs/data structures
It defines internal `_F*` flags, public `O_*` open flags, `F_*` fcntl commands and lock types, `AT_*` path-operation flags, `LOCK_*` flock commands, `FD_CLOEXEC`, `struct flock`, and `struct eflock`. It declares `open`, `openat`, `creat`, `fcntl`, `flock`, and `futimesat`, plus `_open`/`_fcntl` internal prototypes for libc builds.

## Control flow
Feature macros gate POSIX.1-2008 flags, BSD/MISC flags, GNU/Cygwin extensions, ATFILE APIs, and internal libc declarations. Cygwin excludes the local `struct flock` definition and adds binary/text and Linux-like flags.

## Dependencies
It includes `<_ansi.h>`, `<sys/cdefs.h>`, `<sys/types.h>`, `<sys/stat.h>`, and under GNU visibility `<sys/time.h>`.

## Integration points
Public `<fcntl.h>` can use this default implementation. File I/O wrappers and OS syscall layers must use matching flag values and lock structure layouts.

## Risks
Flag numeric values are ABI and syscall-contract sensitive. The local `struct flock` uses `long` offsets, so large-file behavior needs separate handling where required.

## Test/build signals
Compile tests should cover feature-profile visibility. Runtime tests should exercise open modes, close-on-exec, nonblocking flags, file locks, `openat`, and Cygwin-specific binary/text behavior where applicable.
