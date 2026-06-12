# Research: sources/newlib-cygwin/newlib/libc/machine/spu/include/ea.h

## Purpose
Defines the public SPU effective-address API surface, types, and prototypes that let SPU code address and operate on host/effective-address memory.

## Important APIs/Data Structures
Public macros/constants include `__EA_H`, `__ea`, `__EA32__`, `MAP_FAILED_EA`. Types include `iovec_ea`. Prototypes or API names include `__ea`, `iovec_ea`, `mmap_ea`, `munmap_ea`, `mremap_ea`, `msync_ea`, `calloc_ea`, `free_ea`, `malloc_ea`, `realloc_ea`, `posix_memalign_ea`, `memcpy_ea`, `memmove_ea`, `strcpy_ea`, `strncpy_ea`, `strcat_ea`, `strncat_ea`, `memcmp_ea`, `strcmp_ea`, `strncmp_ea`, `memchr_ea`, `strchr_ea`, `strcspn_ea`, `strpbrk_ea`, `strrchr_ea`, `strspn_ea`, `strstr_ea`, `memset_ea`, `strlen_ea`, `read_ea`, `pread_ea`, `readv_ea`, plus 3 more.

## Control Flow
This header has compile-time flow only: it selects address-size types and exposes function prototypes. Runtime behavior is supplied by the matching `_ea.c` implementations.

## Dependencies
Depends on SPU compiler support for the `__ea` address space, target integer widths, and the libc machine implementations listed in the SPU Makefile fragment.

## Integration Points
Included by EA memory, allocation, mmap, and read/write implementations, and by applications that need to call those APIs directly.

## Risks
Risks include ABI-size mismatch between declarations and implementation, especially across EA32/EA64 builds, and exposing prototypes for functions not built when EA support is disabled.

## Test/Build Signals
Build signals are clean inclusion under SPU EA compiler modes. Runtime signals are caller/implementation ABI agreement for allocation, memory movement, and file-descriptor I/O into EA buffers.
