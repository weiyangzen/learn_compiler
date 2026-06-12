# Research: sources/uclibc-ng/libc/sysdeps/linux/common/lstat.c
## Purpose
Implements the uClibc Linux wrapper for symlink status query.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include fstatat64, lstat, lstat64, newfstatat, statx.
Notable symbols/macros detected in this file:
- `lstat`
- `stat`
- `statx`
- `kernel_stat64`
- `kernel_stat`
- `lstat64`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `unistd.h`
- `sys/stat.h`
- `bits/uClibc_arch_features.h`
- `fcntl.h`
- `fcntl.h`
- `fcntl.h`
- `statx_cp.h`
- `xstatconv.h`
- kernel syscall numbers: `__NR_fstatat64`, `__NR_lstat`, `__NR_lstat64`, `__NR_newfstatat`, `__NR_statx`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `libc_hidden_def(lstat)`, `libc_hidden_def(lstat)`, `libc_hidden_def(lstat)`, `libc_hidden_def(lstat)`, `libc_hidden_def(lstat64)`.
- Kernel integration is through `__NR_fstatat64`, `__NR_lstat`, `__NR_lstat64`, `__NR_newfstatat`, `__NR_statx`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
- ABI tests should validate structure sizes, field offsets, and large-file variants against installed headers and kernel results.
