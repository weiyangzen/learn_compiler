# Research: sources/uclibc-ng/libc/sysdeps/linux/common/access.c

## Purpose
Implements `access` either directly or through `faccessat` when only the newer syscall is available.

## Important APIs/Data Structures
Exports `access(const char *, int)` using `_syscall2` or a wrapper around `faccessat(AT_FDCWD, pathname, mode, 0)`.

## Control Flow
Compile-time selection chooses the direct `access` syscall when present; otherwise it maps to `faccessat` with current working directory semantics.

## Dependencies
Includes `<sys/syscall.h>`, `<unistd.h>`, `and <fcntl.h> in the faccessat` fallback.

## Integration Points
Supplies the POSIX file accessibility check and ties older libc API to newer at-family syscalls.

## Risks
Fallback semantics must exactly match `access`; incorrect flags or directory fd would change permission checks.

## Test/Build Signals
Build on targets with and without `__NR_access; runtime tests should check F_OK`, `R_OK`, `W_OK`, and missing paths.

