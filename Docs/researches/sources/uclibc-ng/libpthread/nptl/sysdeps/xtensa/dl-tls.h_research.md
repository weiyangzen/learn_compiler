# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/dl-tls.h

## Purpose

`dl-tls.h` defines Xtensa dynamic-loader TLS descriptor types and the `__tls_get_addr` interface.

## Important APIs/Data Structures

It declares `tls_index`, `struct tlsdesc_dynamic_arg`, FDPIC and non-FDPIC variants of `struct tlsdesc`, `_dl_tlsdesc_return`, `_dl_make_tlsdesc_dynamic`, `_dl_tlsdesc_dynamic`, and `TLS_DTV_UNALLOCATED`.

## Control Flow

There is no executable flow in the header. Compile-time flow selects an FDPIC descriptor layout with `entry` first and `argument` second, or a non-FDPIC layout with an argument union followed by the resolver entry.

## Dependencies

It depends on ELF loader types such as `struct link_map`, basic C size types, and the Xtensa dynamic linker TLS descriptor implementation included by the assembly wrapper.

## Integration Points

The header is shared by libc static TLS support, dynamic TLS descriptor resolution, and code generation for TLS relocations on Xtensa.

## Risks

The descriptor field order is ABI-sensitive. FDPIC and non-FDPIC layouts are intentionally different, so applying the wrong layout would make resolver assembly read the wrong words. `TLS_DTV_UNALLOCATED` must match DTV lazy-allocation checks.

## Test/Build Signals

Build signals are successful compilation of Xtensa TLS descriptor assembly and C users of `tls_index`. Runtime signals are correct `__thread` access in static and dynamically linked Xtensa binaries.
