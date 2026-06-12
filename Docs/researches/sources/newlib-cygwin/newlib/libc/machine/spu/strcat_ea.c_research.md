# Research: sources/newlib-cygwin/newlib/libc/machine/spu/strcat_ea.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/strcat_ea.c` implements effective-address string concatenation by measuring both strings and copying the source behind the destination terminator.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strcat_ea`.
- EA compatibility aliases: `strcat_ea`.
- Direct includes: `ea.h`, `ea_internal.h`, `stddef.h`, `string.h`.
- Core data structures include `__ea` pointers, `size_ea_t` lengths, cacheline-local buffers from EA helper code, and syscall argument records where applicable.

## Control Flow

The routine measures EA strings with `strlen_ea` as needed, computes the effective-address destination range, copies bytes through `memcpy_ea`, and uses `memset_ea` where a bounded API requires explicit NUL padding or termination.

## Dependencies

The file depends on direct includes `ea.h`, `ea_internal.h`, `stddef.h`, `string.h`; EA support headers such as `<ea.h>`/`ea_internal.h`, EA cache helpers, and Linux syscall packaging.

## Integration Points

This file integrates with the SPU libea/effective-address API, bridging public EA string or I/O calls to cacheline helpers and Linux/PPE services.

## Risks

EA/local pointer conversions, cacheline boundaries, and `size_ea_t` arithmetic must stay correct for both 32-bit and 64-bit effective addresses.

## Test and Build Signals

Source size signal: 55 lines. EA tests should cover cacheline boundaries, short and long strings, NULL/not-found results, and 32-bit versus 64-bit EA builds where supported.
