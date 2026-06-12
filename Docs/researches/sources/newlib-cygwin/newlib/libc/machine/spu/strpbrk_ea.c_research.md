# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strpbrk_ea.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strpbrk_ea.c` implements effective-address accept-set scanning by reusing `strcspn_ea` and converting the offset back to an EA pointer.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strpbrk_ea`.
- EA compatibility aliases: `strpbrk_ea`.
- Direct includes: `ea.h`, `ea_internal.h`, `spu_cache.h`, `stddef.h`, `string.h`.
- Core data structures include `__ea` pointers, `size_ea_t` lengths, cacheline-local buffers from EA helper code, and syscall argument records where applicable.

## Control Flow

The routine delegates most scanning to another EA primitive, then converts the resulting length/offset into the API's required pointer-or-NULL return form.

## Dependencies

The file depends on direct includes `ea.h`, `ea_internal.h`, `spu_cache.h`, `stddef.h`, `string.h`; EA support headers such as `<ea.h>`/`ea_internal.h`, EA cache helpers, and Linux syscall packaging.

## Integration Points

This file integrates with the SPU libea/effective-address API, bridging public EA string or I/O calls to cacheline helpers and Linux/PPE services.

## Risks

EA/local pointer conversions, cacheline boundaries, and `size_ea_t` arithmetic must stay correct for both 32-bit and 64-bit effective addresses.

## Test and Build Signals

Source size signal: 47 lines. EA tests should cover cacheline boundaries, short and long strings, NULL/not-found results, and 32-bit versus 64-bit EA builds where supported.
