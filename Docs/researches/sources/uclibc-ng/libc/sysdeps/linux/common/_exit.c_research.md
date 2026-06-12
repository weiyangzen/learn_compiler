# Research: sources/uclibc-ng/libc/sysdeps/linux/common/_exit.c

## Purpose
Implements process termination through the Linux exit syscall, preferring `exit_group` for threaded modern kernels.

## Important APIs/Data Structures
Exports hidden `_exit(int)` and weak `_Exit` under `__USE_ISOC99`.

## Control Flow
Preprocessor may remap `__NR_exit` to `__NR_exit_group` for threaded builds on Linux 2.6+. `_exit` loops forever invoking the syscall and, if the syscall returns unexpectedly, executes an architecture abort instruction if available.

## Dependencies
Includes `<unistd.h>`, `<stdlib.h>`, `<sys/syscall.h>`, `and bits/kernel-features.h`.

## Integration Points
Used by libc termination paths, ISO C `_Exit`, and process cleanup after `exec`/fork failures.

## Risks
Wrong syscall choice can terminate only one thread instead of the process; missing abort instruction only matters if the kernel unexpectedly returns.

## Test/Build Signals
Threaded runtime tests should verify `_exit` terminates the whole process; build logs may warn for architectures lacking `__UCLIBC_ABORT_INSTRUCTION__`.

