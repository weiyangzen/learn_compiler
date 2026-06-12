# Research: sources/uclibc-ng/libpthread/nptl_db/td_thr_tls_get_addr.c

## Purpose

`td_thr_tls_get_addr.c` resolves the address of a TLS variable for a thread and shared object.

## Important APIs/Data Structures

The exported API is `td_thr_tls_get_addr(const td_thrhandle_t *, psaddr_t map_address, size_t offset, psaddr_t *address)`. It reads `link_map.l_tls_modid` and calls `td_thr_tlsbase`.

## Control Flow

The function obtains the TLS module ID from the inferior `link_map`, maps missing capability to `TD_NOAPLIC`, resolves the module base with `td_thr_tlsbase`, and adds the symbol offset.

## Dependencies

It depends on `link.h`, TLS descriptors in `structs.def`, and the base-resolution logic in `td_thr_tlsbase.c`.

## Integration Points

This is the debugger path for evaluating `__thread` variables in shared libraries.

## Risks

Risks include missing `link_map` TLS descriptors, modules without TLS, deferred TLS allocation, and stale offsets from debug info.

## Test/Build Signals

Tests should resolve TLS addresses for the main executable and a shared object, including a module not yet allocated for a thread.
