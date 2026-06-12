# Research: sources/newlib-cygwin/newlib/libc/machine/spu/memcpy_ea.c

## Purpose
Implements SPU effective-address `memcpy_ea` by moving data through the SPU cache in 128-byte-aware chunks while preserving the libc-style memory operation contract.

## Important APIs/Data Structures
Defines function(s) `memcpy_ea`. Includes `string.h`, `stddef.h`, `ea_internal.h`, `ea.h`, `spu_cache.h`, `../../string/local.h`. Notable helper calls/macros include `COMPAT_EA_ALIAS`, `memcpy_ea`, `__cache_fetch`, `ROUND_UP_NEXT_128`, `three_way_min`, `__cache_fetch_dirty`, `memcpy`.

## Control Flow
The function iterates while bytes remain, fetches source and/or destination EA cachelines, chooses a local transfer length that does not cross relevant cacheline boundaries, delegates the byte operation to the local-store libc primitive, advances EA pointers, and returns the original destination or comparison result.

## Dependencies
Depends on `<ea.h>`, `<spu_cache.h>`, `ea_internal.h` rounding/min helpers, compatibility aliases, and local memory/string primitives.

## Integration Points
Provides the EA-address-space implementation for `memcpy_ea` and is included only when SPU EA support is enabled.

## Risks
Risks include dirty-cache fetch/writeback mistakes, overlap handling for memmove, cacheline boundary off-by-one errors, and EA32/EA64 alias mismatches.

## Test/Build Signals
Build signals are clean EA-mode compilation. Runtime signals are unaligned, zero-length, cross-cacheline, overlap, and large-transfer tests against host-visible EA memory.
