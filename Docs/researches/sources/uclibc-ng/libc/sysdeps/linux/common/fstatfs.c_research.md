# Research: sources/uclibc-ng/libc/sysdeps/linux/common/fstatfs.c
## Purpose
Implements the uClibc Linux wrapper for fd filesystem status query.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include fstatfs, libc_fstatfs.
Notable symbols/macros detected in this file:
- `__libc_fstatfs`
- `statfs`
- `fstatfs`
- `__NR___libc_fstatfs`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `sys/vfs.h`
- `string.h`
- kernel syscall numbers: `__NR_fstatfs`, `__NR_libc_fstatfs`

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `weak_alias(__libc_fstatfs,fstatfs)`.
- Kernel integration is through `__NR_fstatfs`, `__NR_libc_fstatfs`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
- ABI tests should validate structure sizes, field offsets, and large-file variants against installed headers and kernel results.
