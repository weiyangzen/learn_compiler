# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/libc-tls.c

## Purpose

`libc-tls.c` supplies Xtensa libc-side TLS handling and a static-binary-capable `__tls_get_addr`.

## Important APIs/Data Structures

It includes the generic libc TLS implementation, then defines `__tls_get_addr(tls_index *ti)` when `USE_TLS` is enabled. It uses `dtv_t`, `THREAD_DTV()`, and the `tls_index` fields `ti_module` and `ti_offset`.

## Control Flow

`__tls_get_addr` reads the current thread DTV and returns `dtv[1].pointer.val + ti->ti_offset`. The comment documents the static-link assumption that the module is always 1 and the binary has a PT_TLS segment.

## Dependencies

Dependencies are `sysdeps/generic/libc-tls.c`, Xtensa `dl-tls.h`, and TLS macros from the architecture `tls.h` header.

## Integration Points

This function is called by compiler-generated TLS access sequences and dynamic/static TLS support. It connects the Xtensa thread pointer/DTV layout to the C ABI visible symbol.

## Risks

The implementation ignores `ti_module`; it is correct only for the stated static use case. Wrong DTV initialization or absent PT_TLS would produce bad addresses, and lazy dynamic TLS would need a fuller resolver path.

## Test/Build Signals

Signals are successful static Xtensa linking with `__thread`, runtime reads/writes to static TLS variables, and no unresolved `__tls_get_addr` references.
