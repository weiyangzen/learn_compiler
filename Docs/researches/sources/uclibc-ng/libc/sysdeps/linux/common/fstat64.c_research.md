# Research: sources/uclibc-ng/libc/sysdeps/linux/common/fstat64.c
## Purpose
Implements the uClibc Linux wrapper for large-file fd status query.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include fstat64, statx, syscall_fstat64.
Notable symbols/macros detected in this file:
- `_syscall2`
- `fstat64`
- `kernel_stat64`
- `stat64`
- `statx`
- `__NR___syscall_fstat64`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `_lfs_64.h`
- `sys/syscall.h`
- `linux/version.h`
- `unistd.h`
- `sys/stat.h`
- `xstatconv.h`
- `fcntl.h`
- `statx_cp.h`
- kernel syscall numbers: `__NR_fstat64`, `__NR_statx`, `__NR_syscall_fstat64`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `libc_hidden_def(fstat64)`, `libc_hidden_def(fstat64)`.
- Kernel integration is through `__NR_fstat64`, `__NR_statx`, `__NR_syscall_fstat64`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Large-file and 32/64-bit ABI conditionals are sensitive to argument ordering and type width.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
- ABI tests should validate structure sizes, field offsets, and large-file variants against installed headers and kernel results.
