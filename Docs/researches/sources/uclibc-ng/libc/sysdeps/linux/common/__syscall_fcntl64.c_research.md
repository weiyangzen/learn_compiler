# Research: sources/uclibc-ng/libc/sysdeps/linux/common/__syscall_fcntl64.c

## Purpose
Provides the 32-bit `fcntl64` wrapper when the architecture has `__NR_fcntl64`.

## Important APIs/Data Structures
Exports `fcntl64 and internal __NC(fcntl64) via _syscall3`, `guarded by _lfs_64.h`, `__NR_fcntl64`, `and __WORDSIZE == 32`.

## Control Flow
The public varargs wrapper extracts the long argument, calls the nocancel syscall directly for nonblocking commands or single-threaded execution, and enables async cancellation for blocking lock commands.

## Dependencies
Includes `<_lfs_64.h>`, `<sys/syscall.h>`, `bits/wordsize.h`, `plus <stdarg.h>`, `<cancel.h>`, `and <fcntl.h>` under the active guard.

## Integration Points
Complements `__syscall_fcntl.c` for large-file locking and descriptor operations on 32-bit systems.

## Risks
Wrong guard logic may duplicate `fcntl64` or omit it; blocking lock cancellation must remain aligned with `fcntl`.

## Test/Build Signals
32-bit large-file builds should link `fcntl64; runtime tests should exercise F_GETLK64`, `F_SETLK64`, `and cancellable F_SETLKW64`.

