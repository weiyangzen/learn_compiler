# Research: sources/uclibc-ng/ldso/ldso/xtensa/dl-tlsdesc.S

## Purpose
Implements Xtensa assembly helpers for ELF TLS descriptors in the dynamic linker. It provides the fast return path for static TLS descriptors and the dynamic descriptor resolver that falls back to `__tls_get_addr` when needed.

## Important APIs/Data Structures
Exports hidden entries `_dl_tlsdesc_return and`, `for shared builds`, `_dl_tlsdesc_dynamic. It uses THREAD_DTV`, `dtv_t`, `TLS descriptor offsets such as TLSDESC_GEN_COUNT`, `TLSDESC_MODID`, `TLSDESC_MODOFF`, `TLS_DTV_UNALLOCATED`, and ABI-specific return/call sequences.

## Control Flow
`_dl_tlsdesc_return` adds the descriptor offset to the thread pointer and returns. `_dl_tlsdesc_dynamic` loads the DTV, checks whether the descriptor generation is current and the module slot is allocated, returns the cached module pointer plus offset on the fast path, or calls `__tls_get_addr` on the slow path.

## Dependencies
Depends on `<sysdep.h>`, `<tls.h>`, `tlsdesc.h`, Xtensa thread-pointer register access, FDPIC jump-target macros when enabled, and ABI mode macros for windowed versus call0.

## Integration Points
Used by TLS descriptor relocations from `xtensa/elfinterp.c` and by shared-object code generated for Xtensa TLS descriptor models.

## Risks
The fast path reads thread-local DTV internals directly; layout or offset mismatches cause incorrect TLS addresses. Slow-path call/return code differs by ABI and must preserve the descriptor argument correctly.

## Test/Build Signals
Build shared Xtensa TLS configurations for both ABI modes. Runtime tests should cover already-allocated TLS modules, unallocated modules that trigger `__tls_get_addr`, and FDPIC descriptor indirection.
