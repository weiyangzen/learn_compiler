# Research: sources/newlib-cygwin/libgloss/m68k/cf-sbrk.c

## Purpose

Implements ColdFire heap growth for malloc and related libc allocation.

## Important APIs and Data Structures

Exports `sbrk(int)`. Uses linker symbol `__end`, global `__heap_limit` set by startup, and the current stack pointer as fallback heap limit.

## Control Flow

A static heap pointer starts at `__end`. The function determines the limit from `__heap_limit` or `sp - 256`, rejects negative growth or overflow beyond the limit with `ENOMEM`, otherwise advances the heap and returns the previous base.

## Dependencies

Depends on `cf-crt1.c` setting `__heap_limit` when available and on linker section symbols being aligned.

## Integration Points

Used by newlib allocation in ColdFire hosted and unhosted runtimes.

## Risks

No locking is provided. Negative increments are rejected, so it cannot shrink the heap. The fallback stack guard is only a fixed 256 bytes.

## Test and Build Signals

Signals include malloc working until the configured heap limit and returning allocation failure with `ENOMEM` once the limit is crossed.
