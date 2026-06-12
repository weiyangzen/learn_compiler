# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygmalloc.h

## Purpose

`cygmalloc.h` declares Cygwin's dlmalloc-backed allocation interface and the build-time hooks used when compiling the malloc implementation or compiling code inside the Cygwin DLL. It separates exported prefixed allocator symbols from internal lock and initialization wiring.

## Important APIs and Data Structures

- `dlmalloc()`, `dlfree()`, `dlrealloc()`, `dlcalloc()`, `dlmemalign()`, `dlvalloc()`, `dlmalloc_usable_size()`, `dlmalloc_trim()`, `dlmallopt()`, and `dlmalloc_stats()` are the prefixed allocator entry points.
- `MALLOC_ALIGNMENT` defaults to 16 bytes unless already supplied by the target configuration.
- When building `malloc.cc`, `MALLOC_FAILURE_ACTION` maps failure to `__set_ENOMEM()` and `USE_DL_PREFIX` enables prefixed dlmalloc symbols.
- Under `__INSIDE_CYGWIN__`, `__malloc_lock()` and `__malloc_unlock()` use the global `mallock` `SRWLOCK`, and `malloc_init()` is declared.

## Control Flow

Allocator consumers call the `dl*` entry points directly or through Cygwin's public malloc layer. The malloc implementation compiles with `DLMALLOC_VERSION`, installs the Cygwin ENOMEM failure action, and emits prefixed symbols. Internal Cygwin code compiles lock macros around allocator critical sections and initializes allocator state through `malloc_init()`.

## Dependencies

The header depends on C/C++ linkage, `size_t`, Windows `SRWLOCK`, the `NO_COPY` attribute macro, and dlmalloc's configuration macros when compiling the allocator implementation.

## Integration Points

This file integrates newlib/Cygwin malloc behavior with dlmalloc and the Cygwin DLL's process-wide synchronization. It is distinct from `cygheap_malloc.h`: `cygmalloc.h` serves normal heap allocation, while cygheap allocation serves internal process metadata.

## Risks

The conditional macros change behavior based on compilation unit, so including the header with incorrect defines can omit locking or failure handling. Alignment must remain ABI-compatible across architectures. Allocator lock misuse can deadlock or corrupt heap metadata, especially if called from signal-sensitive or loader-lock-sensitive paths.

## Test and Build Signals

Build signals include successful compilation both while building `malloc.cc` and while compiling internal Cygwin consumers. Runtime signals include correct ENOMEM propagation, allocator alignment, no heap corruption under concurrent allocation, functioning `mallopt`/trim/stat paths, and clean initialization through `malloc_init()`.
