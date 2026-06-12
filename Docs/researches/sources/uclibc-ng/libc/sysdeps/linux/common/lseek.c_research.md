# Research: sources/uclibc-ng/libc/sysdeps/linux/common/lseek.c
## Purpose
Implements the uClibc Linux wrapper for file offset update.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include llseek, lseek, lseek_nocancel.
Notable symbols/macros detected in this file:
- `__NC(lseek)`
- `__NC`
- `__NR___lseek_nocancel`

## Control Flow
Runtime flow is intentionally thin: arguments enter the libc wrapper, the generated syscall macro invokes the kernel, and common syscall error handling maps negative errno-range results to `errno` plus `-1` unless the file uses a no-error variant.

## Dependencies
- `sys/syscall.h`
- `unistd.h`
- `cancel.h`
- `endian.h`
- `errno.h`
- kernel syscall numbers: `__NR_llseek`, `__NR_lseek`, `__NR_lseek_nocancel`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Kernel integration is through `__NR_llseek`, `__NR_lseek`, `__NR_lseek_nocancel`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Error mapping must preserve libc conventions: kernel failures become `-1` with `errno`, while successful zero/positive returns remain untouched.
- Large-file and 32/64-bit ABI conditionals are sensitive to argument ordering and type width.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
