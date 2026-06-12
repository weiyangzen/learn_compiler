# Research: sources/uclibc-ng/ldso/include/dl-syscall.h

## Purpose
Defines dynamic-loader-private syscall wrappers that can run before libc and `errno` are fully available.

## Important APIs/Data Structures
Declares `_dl_errno and redefines __set_errno for UCLIBC_LDSO. Defines inline wrappers for _dl_exit`, `_dl_close`, `_dl_open`, `_dl_write`, `_dl_read`, `_dl_mprotect`, `_dl_stat`, `_dl_fstat`, `_dl_munmap`, `UID/GID/PID getters`, `and many additional syscalls later in the file. Provides stat/statx conversion helper __cp_stat_statx` when needed.

## Control Flow
The header includes architecture syscall machinery, then selects syscall variants with preprocessor checks for kernel ABI, time64, deprecated syscalls, `statx`, and open/openat availability. Wrappers call `INLINE_SYSCALL` or `_syscallN` macros directly.

## Dependencies
Depends on `sys/syscall.h`, `linux/version.h`, `arch dl-syscalls.h`, `bits/mman.h`, `stat/fcntl/kernel type headers`, `dl-string.h`, and uClibc architecture feature headers.

## Integration Points
Used by rtld file loading, mapping, permission changes, identity checks, error output, and exit paths before normal libc symbols can be used.

## Risks
Syscall selection is highly architecture- and kernel-version-sensitive. Stat/statx translation bugs can make the loader reject valid libraries or mis-handle file identity. `_dl_exit` is fatal and used in error paths, so incorrect invocation ends process startup.

## Test/Build Signals
Cross-compile against architectures with old stat, newfstatat, statx, openat-only, and time64 configurations. Runtime smoke tests should load DSOs from filesystem paths and exercise secure-exec identity checks.
