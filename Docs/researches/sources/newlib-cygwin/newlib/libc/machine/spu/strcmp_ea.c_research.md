# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strcmp_ea.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strcmp_ea.c` implements effective-address string comparison by cacheline-fetching both strings and stopping at a difference or NUL.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strcmp_ea`.
- EA compatibility aliases: `strcmp_ea`.
- Direct includes: `ea.h`, `ea_internal.h`, `spu_cache.h`, `spu_intrinsics.h`, `stddef.h`, `string.h`, `strncmp.h`, `sys/param.h`.
- Core data structures include `__ea` pointers, `size_ea_t` lengths, cacheline-local buffers from EA helper code, and syscall argument records where applicable.

## Control Flow

The routine advances through effective-address memory in cache-sized chunks using EA helper fetches, applies local-storage string or memory primitives to each fetched chunk, and converts local offsets back into `__ea` pointer results when a terminal condition is found.

## Dependencies

The file depends on direct includes `ea.h`, `ea_internal.h`, `spu_cache.h`, `spu_intrinsics.h`, `stddef.h`, `string.h`, `strncmp.h`, `sys/param.h`; SPU vector intrinsics and 16-byte local-storage load semantics; EA support headers such as `<ea.h>`/`ea_internal.h`, EA cache helpers, and Linux syscall packaging.

## Integration Points

This file integrates with the SPU libea/effective-address API, bridging public EA string or I/O calls to cacheline helpers and Linux/PPE services.

## Risks

EA/local pointer conversions, cacheline boundaries, and `size_ea_t` arithmetic must stay correct for both 32-bit and 64-bit effective addresses.

## Test and Build Signals

Source size signal: 86 lines. EA tests should cover cacheline boundaries, short and long strings, NULL/not-found results, and 32-bit versus 64-bit EA builds where supported.
