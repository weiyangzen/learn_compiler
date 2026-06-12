# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/generic/libc-tls.c

## Purpose
This file initializes TLS for statically linked applications. It scans program headers for a `PT_TLS` segment, allocates and aligns the initial TLS/TCB block, installs a static DTV, initializes the thread pointer, and creates a fake link map so the generic TLS runtime can operate without a dynamic linker-created map.

## Important APIs/Data Structures
- Functions: `__libc_setup_tls`, `_dl_tls_setup`, and weak `__pthread_initialize_minimal`.
- Static state: `static_dtv`, `static_slotinfo`, `static_map`, and global TLS counters/sizes such as `_dl_tls_max_dtv_idx`, `_dl_tls_static_size`, `_dl_tls_static_used`, `_dl_tls_static_align`, and `_dl_tls_generation`.
- Consumes `ElfW(Phdr)` program headers, `dtv_t`, `struct link_map`, and architecture macros from `tls.h`.

## Control Flow
- `__libc_setup_tls` searches `_dl_phdr` for `PT_TLS`, records memory size, file size, init image, and alignment.
- It allocates memory using `sbrk` or `mmap` for FDPIC/static PIE no-MMU cases, with separate branches for `TLS_TCB_AT_TP` and `TLS_DTV_AT_TP`.
- It aligns the block, initializes `static_dtv`, copies the TLS initialization image, installs the DTV, calls `TLS_INIT_TP`, and populates the fake link map/slotinfo.
- `_dl_tls_setup` handles late setup when startup skipped TLS data structures; weak `__pthread_initialize_minimal` calls `__libc_setup_tls` for non-libpthread use.

## Dependencies
- Depends on `ldsodefs.h`, `tls.h`, ELF/link headers, `unistd.h`, `sys/mman.h`, and libc memory/string APIs.
- Requires architecture TLS macros to define whether the TCB is at the thread pointer or the DTV is at the thread pointer.
- Uses `_dl_phdr` and `_dl_phnum` supplied by startup code.

## Integration Points
- Architecture `libc-tls.c` files include this implementation before defining their local `__tls_get_addr` wrappers.
- Feeds global TLS layout information consumed by `generic/dl-tls.c` and pthread thread creation.
- The weak minimal pthread initializer lets libc set up TLS even when libpthread is absent.

## Risks
- Allocation occurs before normal libc facilities are fully safe; error handling aborts on thread-pointer setup failure.
- Alignment and offset calculations must match the active architecture `tls.h` exactly.
- FDPIC/static PIE/no-MMU branches use `mmap` instead of `sbrk`; configuration mistakes can break early process startup.

## Test/Build Signals
- Static binaries with and without `PT_TLS` should start successfully and read/write `__thread` variables.
- Build with `STATIC_PIE` and FDPIC/no-MMU configurations where supported to exercise alternate allocation branches.
