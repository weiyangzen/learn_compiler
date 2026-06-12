# Research: sources/newlib-cygwin/newlib/libc/machine/mips/memcpy.c

## Purpose

`memcpy.c` is the MIPS C implementation of `memcpy`, tuned through compiler-visible word copies, prefetching, and target-specific unaligned-access choices.

## Important APIs and Data Structures

The exported API is `void *memcpy(void *, const void *, size_t)`. Important local structures include `reg_t`, byte bitfield unions for tail copies, packed `struct ulw` for unaligned word access on supported targets, and tuning macros such as `CACHE_LINE`, `BLOCK_SIZE`, `PREF_AHEAD`, `UNALIGNED_INSTR_SUPPORT`, and `HW_UNALIGNED_SUPPORT`.

## Control Flow

The routine handles short or alignment-prefix bytes first, chooses aligned or unaligned word loops depending on source and destination alignment and target support, prefetches ahead when enabled, copies blocks of eight or sixteen words, and finishes remaining words and bytes.

## Dependencies

It depends on `<string.h>`, MIPS compiler tuning macros, `__mips64`, `_MIPS_SIM`, `__mips_isa_rev`, optional `__nanomips__`, and GCC attributes/builtins.

## Integration Points

This C routine is selected by the MIPS build fragment as the libc `memcpy`, replacing the generic implementation while remaining callable through the standard C ABI.

## Risks

The main risks are unaligned-access assumptions, prefetching beyond safe regions when checks are disabled, and strict-aliasing or packed-struct code generation differences across compilers. Overlap remains undefined as required by `memcpy`.

## Test and Build Signals

Build signals include successful compilation for 32-bit, 64-bit, nanoMIPS, and ISA revision variants. Runtime tests should cover every alignment combination, zero length, small lengths below one block, large cache-line-sized copies, and comparison against a bytewise reference.
