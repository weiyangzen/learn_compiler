# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/generic/dl-tls.c

## Purpose
This generic C file implements ELF TLS bookkeeping for libc.a: static TLS allocation, DTV allocation/initialization, module ID assignment, slotinfo updates, deferred dynamic TLS allocation, and `__tls_get_addr` for shared builds. It is the central runtime implementation behind the architecture TLS headers.

## Important APIs/Data Structures
- Major functions: `_dl_allocate_static_tls`, `_dl_next_tls_modid`, `_dl_determine_tlsoffset`, `_dl_tls_setup`, `_dl_allocate_tls_storage`, `_dl_allocate_tls_init`, `_dl_allocate_tls`, `_dl_deallocate_tls`, `_dl_update_slotinfo`, `__tls_get_addr`, and `_dl_add_to_slotinfo`.
- Core data structures: `dtv_t`, `struct link_map`, `struct dtv_slotinfo_list`, per-module `slotinfo`, and global `GL(dl_tls_*)` state.
- Important constants/macros include `TLS_STATIC_SURPLUS`, `TLS_DTV_UNALLOCATED`, `TLS_TCB_AT_TP`, `TLS_DTV_AT_TP`, `DTV_SURPLUS`, `GET_ADDR_MODULE`, and `GET_ADDR_OFFSET`.

## Control Flow
- Module loading calls `_dl_next_tls_modid` and `_dl_add_to_slotinfo` to reserve and publish TLS module metadata.
- Startup or lazy setup calls `_dl_tls_setup` and, in shared builds, `_dl_determine_tlsoffset` to compute static TLS layout.
- New threads call `_dl_allocate_tls_storage` and `_dl_allocate_tls_init`; these allocate a TCB/static TLS block, install the DTV, copy TLS init images, zero BSS, and mark dynamic TLS as `TLS_DTV_UNALLOCATED`.
- `__tls_get_addr` checks DTV generation, updates slotinfo when needed, lazily allocates dynamic TLS blocks, and returns `base + offset`.
- `_dl_deallocate_tls` frees non-static TLS entries, the DTV, and optionally the TCB/static block.

## Dependencies
- Includes `tls.h`, `dl-tls.h`, `ldsodefs.h`, ELF/link-map headers, libc allocation/string functions, and asserts.
- Requires the active architecture TLS header to define the TCB/DTV layout macros used by all pointer arithmetic.
- Shared-build portions rely on generation counters and the current thread's DTV access macros.

## Integration Points
- Included or linked with architecture-specific TLS wrappers such as `libc-tls.c` files in this work item.
- Serves dynamically loaded TLS modules and pthread thread creation through `_dl_allocate_tls` and `_dl_deallocate_tls`.
- Coordinates with `generic/libc-tls.c`, which initializes the initial static TLS state for static programs.

## Risks
- TLS layout math is architecture-sensitive; off-by-one or alignment errors corrupt arbitrary per-thread data.
- DTV generation updates intentionally ignore incomplete younger slots; weakening that ordering can race dynamic loading.
- Allocation failure paths abort in shared mode, so memory pressure behavior is severe.
- Deferred allocation must free/reinitialize stale non-static entries correctly when slotinfo changes.

## Test/Build Signals
- Build with architectures using both `TLS_TCB_AT_TP` and `TLS_DTV_AT_TP` layouts.
- Runtime tests should cover static TLS, dynamic TLS after dlopen, repeated thread creation/destruction, and TLS variables with nontrivial alignment.
