# Research: sources/uclibc-ng/libc/sysdeps/linux/common/__syscall_fcntl.c

## Purpose
Implements `fcntl` and the internal nocancel `__NC(fcntl)` wrapper, including 32-bit large-file lock command routing.

## Important APIs/Data Structures
Exports `fcntl`, `hidden libc aliases`, `and sometimes aliases fcntl64 to fcntl. Important commands are F_GETLK64`, `F_SETLK64`, `F_SETLKW64`, `F_SETLKW`, `and F_SETLKW64`.

## Control Flow
The nocancel path routes 64-bit lock commands to `fcntl64` on 32-bit when needed, otherwise calls `fcntl`. The public varargs wrapper extracts a `long` argument and switches to async cancellation only for blocking lock commands in threaded builds.

## Dependencies
Includes `<sys/syscall.h>`, `<stdarg.h>`, `<cancel.h>`, `<fcntl.h>`, `and bits/wordsize.h`.

## Integration Points
Central to file descriptor control APIs and lock operations; tied to large-file ABI and libc cancellation behavior.

## Risks
Varargs type assumptions, cancellation boundaries, and fallback to `fcntl64` are sensitive; mistakes can corrupt lock structures or make blocking locks non-cancellable.

## Test/Build Signals
Build on 32-bit/64-bit with and without `__NR_fcntl64; runtime tests should cover F_GETFD`, `F_SETFL`, `F_SETLKW`, and 64-bit file locks.

