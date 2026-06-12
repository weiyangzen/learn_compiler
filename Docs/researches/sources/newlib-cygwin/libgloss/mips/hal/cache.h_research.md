# Research: sources/newlib-cygwin/libgloss/mips/hal/cache.h

## Purpose
Internal cache helper header for HAL cache and TLB code. It selects 32-bit versus 64-bit CP0 accessors and provides a generic per-line cache operation loop.

## Important APIs/data structures
Defines accessor aliases such as `mips_getentryhi`, `mips_setentrylo0`, and `mips_getcmgcrbase`. Provides inline `mips_cache_op(vaddr_t kva, size_t n, int lsize, const int op)`.

## Control flow
The inline helper returns for nonpositive lengths, aligns the start and end addresses down to cache-line boundaries, then iterates from first to last affected line invoking `mips_cache(op, addr)`.

## Dependencies
Depends on `<mips/cpu.h>`, `<mips/cm3.h>`, `<mips/m32c0.h>`, `<mips/m64c0.h>`, and `<mips/hal.h>`.

## Integration points
Used by clean, flush, lock, sync, and TLB helpers that need width-neutral CP0 access and cache line iteration.

## Risks
Callers must pass a valid power-of-two line size; zero or bad sizes can underflow or loop incorrectly. The address range calculation intentionally touches partial boundary lines.

## Test/build signals
Compile both MIPS32 and MIPS64 variants. Runtime validation should exercise unaligned ranges and zero-length requests for each cache operation wrapper.
