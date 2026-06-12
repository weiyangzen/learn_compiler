# Research: sources/uclibc-ng/libc/misc/elf/dl-support.c

## Purpose

`dl-support.c` provides dynamic-loader support state for libc, especially cached auxiliary-vector data, program-header metadata, page size, and static TLS initialization hooks.

## Important APIs/Data Structures

- Globals: `_dl_phdr`, `_dl_phnum`, `_dl_pagesize`, `_dl_auxvt[AUX_MAX_AT_ID]`, `and _dl_auxv_start`.
- Initialization API: `void _dl_aux_init(ElfW(auxv_t) *av)`.
- TLS hook when enabled: `_dl_init_static_tls` and `_dl_nothread_init_static_tls(struct link_map *map)`.
- Uses `PAGE_SIZE` fallback for missing `AT_PAGESZ`.

## Control Flow

`_dl_aux_init stores the auxv start pointer`, `caches entries whose type is below AUX_MAX_AT_ID`, `then extracts AT_PHDR`, `AT_PHNUM`, `and AT_PAGESZ into globals. With TLS enabled`, `_dl_nothread_init_static_tls computes the static TLS destination from THREAD_SELF`, updates the DTV slot, copies the TLS initialization image, and zero-fills the remainder.

## Dependencies

It depends on `<link.h>`, `<ldso.h>`, `<elf.h>`, `<bits/uClibc_page.h>`, `and optional TLS headers/functions such as THREAD_DTV`, `mempcpy`, `and memset`.

## Integration Points

It feeds `getauxval`, `dl_iterate_phdr`, static libc dynamic-linker support, and TLS setup in no-thread configurations.

## Risks

Initialization order is critical: auxv-dependent APIs return stale or empty values before `_dl_aux_init`. TLS block size and offset calculations are architecture-sensitive and guarded by compile-time layout macros.

## Test/Build Signals

Build signals include TLS-only code under `USE_TLS` and successful linkage of auxv globals. Runtime tests should query auxv values, iterate program headers, and exercise static TLS initialization in relevant configurations.
