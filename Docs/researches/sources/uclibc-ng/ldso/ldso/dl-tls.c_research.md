# Research: sources/uclibc-ng/ldso/ldso/dl-tls.c

## Purpose
Implements dynamic linker thread-local storage management: module IDs, static TLS layout, DTV allocation/growth, lazy dynamic TLS allocation, and initial thread TLS setup.

## Important APIs/Data Structures
Exports allocation hooks and helpers including `_dl_calloc`, `_dl_realloc`, `_dl_try_allocate_static_tls`, `_dl_allocate_static_tls`, `_dl_next_tls_modid`, `_dl_determine_tlsoffset`, `_dl_tls_setup`, `_dl_get_tls_static_info`, `_dl_allocate_tls_storage`, `_dl_allocate_tls_init`, `_dl_allocate_tls`, `_dl_deallocate_tls`, `_dl_update_slotinfo`, `__tls_get_addr`, `_dl_add_to_slotinfo`, `_dl_initial_error_catch_tsd`, `and init_tls. Uses struct link_map`, `dtv_t`, `struct dtv_slotinfo_list`, TLS model macros, and global TLS counters.

## Control Flow
At startup or first TLS use, slotinfo lists are allocated and static TLS offsets are computed for `TLS_TCB_AT_TP` or `TLS_DTV_AT_TP`. Initial thread storage is allocated, DTV is installed, and TLS images are copied. Dynamically loaded modules get module IDs and slotinfo entries; `__tls_get_addr` updates DTV generations and lazily allocates per-module TLS blocks when first accessed.

## Dependencies
Depends on `<tls.h>`, `<dl-tls.h>`, `<ldsodefs.h>`, `architecture TLS macros such as TLS_INIT_TP`, `THREAD_DTV`, `INSTALL_DTV`, and loader allocation/free hooks.

## Integration Points
Used by object loading when PT_TLS headers are found, relocation interpreters for TLS relocations, thread libraries for TLS initialization, and `dlopen` for new TLS modules.

## Risks
Static TLS surplus is finite; late IE-model TLS can fail. `_dl_realloc` is a placeholder unless libc provides a hook. DTV generation updates are concurrency-sensitive and assume atomic pointer-sized reads.

## Test/Build Signals
Tests should cover initial executable TLS, DSO TLS, `dlopen` TLS, lazy `__tls_get_addr`, static TLS exhaustion, thread creation through libpthread hooks, and both TCB layout models.
