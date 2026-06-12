# Research: sources/uclibc-ng/libc/sysdeps/linux/common/getdents64.c
## Purpose
Implements the uClibc Linux wrapper for 64-bit directory entry retrieval.

## Important APIs/Data Structures
The public/internal entry points are derived from the file name and any aliases; syscall numbers referenced here include getdents, getdents64, syscall_getdents64.
Notable symbols/macros detected in this file:
- `__syscall_getdents64`
- `_syscall3`
- `kernel_dirent64`
- `dirent64`
- `__NR___syscall_getdents64`
- `__getdents64`
- `__getdents`

## Control Flow
Runtime flow calls the available kernel directory syscall, then conditionally translates kernel `dirent` records into the user-visible layout. Compatibility branches handle old kernels, 32-bit versus 64-bit directory records, buffer resizing heuristics, seek rollback, and aliasing to `__getdents64` when no separate syscall exists.

## Dependencies
- `_lfs_64.h`
- `sys/syscall.h`
- `assert.h`
- `errno.h`
- `dirent.h`
- `stddef.h`
- `stdint.h`
- `string.h`
- `unistd.h`
- `sys/param.h`
- kernel syscall numbers: `__NR_getdents`, `__NR_getdents64`, `__NR_syscall_getdents64`

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `strong_alias(__getdents64,__getdents)`.
- Kernel integration is through `__NR_getdents`, `__NR_getdents64`, `__NR_syscall_getdents64`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Error mapping must preserve libc conventions: kernel failures become `-1` with `errno`, while successful zero/positive returns remain untouched.
- Large-file and 32/64-bit ABI conditionals are sensitive to argument ordering and type width.
- Stack/heap fallback sizing must stay bounded and freed on every error path.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
- Directory iteration tests should cover mixed entry names, small buffers, d_type propagation, and 32/64-bit conversion paths.
