# Research: sources/uclibc-ng/libc/sysdeps/linux/common/llseek.c
## Purpose
Implements the uClibc Linux wrapper for 64-bit seek helper.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include llseek.
Notable symbols/macros detected in this file:
- `__NC`
- `__NR__llseek`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `_lfs_64.h`
- `sys/syscall.h`
- `bits/wordsize.h`
- `unistd.h`
- `endian.h`
- `cancel.h`
- kernel syscall numbers: `__NR_llseek`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Kernel integration is through `__NR_llseek`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Large-file and 32/64-bit ABI conditionals are sensitive to argument ordering and type width.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
