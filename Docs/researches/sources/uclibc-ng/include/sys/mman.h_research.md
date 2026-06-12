# Research: sources/uclibc-ng/include/sys/mman.h

## Purpose

`sources/uclibc-ng/include/sys/mman.h` declares memory mapping, protection, locking, shared memory object, and advice interfaces along with `MAP_FAILED` and mode/off_t typedefs. In this subset it should be read as part of the memory mapping API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_MMAN_H 1`
- `#define __need_size_t`
- `#define MAP_FAILED ((void *) -1)`

Important type declarations include:
- `typedef __off_t off_t;`
- `typedef __off64_t off_t;`
- `typedef __mode_t mode_t;`

Exported or inline callable declarations include:
- `extern void *mmap (void *__addr, size_t __len, int __prot, int __flags, int __fd, __off_t __offset) __THROW;`
- `extern void * __REDIRECT_NTH (mmap, (void *__addr, size_t __len, int __prot, int __flags, int __fd, __off64_t __offset), mmap64);`
- `extern void *mmap64 (void *__addr, size_t __len, int __prot, int __flags, int __fd, __off64_t __offset) __THROW;`
- `extern int munmap (void *__addr, size_t __len) __THROW;`
- `extern int mprotect (void *__addr, size_t __len, int __prot) __THROW;`
- `extern int msync (void *__addr, size_t __len, int __flags);`
- `extern int madvise (void *__addr, size_t __len, int __advice) __THROW;`
- `extern int posix_madvise (void *__addr, size_t __len, int __advice) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_MMAN_H`, `__need_size_t)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU`, `__USE_BSD`, `__USE_MISC`, `__USE_XOPEN`, `__USE_LARGEFILE64` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/types.h>`, `#include <stddef.h>`, `#include <bits/mman.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

It connects application calls such as `mmap`, `munmap`, `mprotect`, `mlock`, `shm_open`, `and posix_madvise to uClibc-ng's syscall wrappers and architecture bits/mman.h` constants.

## Risks

Risks include 32/64-bit offset selection, missing large-file aliases, misdeclared variadic or pointer-sized parameters, and feature gates that accidentally expose POSIX or GNU extensions.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/mman.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
