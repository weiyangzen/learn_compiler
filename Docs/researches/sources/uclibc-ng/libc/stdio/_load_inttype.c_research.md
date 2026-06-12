# Research: sources/uclibc-ng/libc/stdio/_load_inttype.c

## Purpose
Loads integer arguments of printf/scanf-derived types into a `uintmax_t` carrier.

## Important APIs/Data Structures
`_load_inttype(int desttype, const void *src, int uflag)` reads char/short/int/long/long long signed or unsigned values based on printf type flags.

## Control Flow
The function branches on signedness and available type widths, narrows promoted ints for char/short, and returns a `uintmax_t` representation.

## Dependencies
Depends on `_stdio.h`, `<printf.h>`, `and compile-time limits such as LONG_MAX`, `LLONG_MAX`, `and SHRT_MAX`.

## Integration Points
Used by `_vfprintf.c` to format integer arguments with shared conversion code.

## Risks
Wrong flag interpretation corrupts variadic argument reads, which is ABI-sensitive and can be architecture-dependent.

## Test/Build Signals
Tests should print all integer length modifiers across signed/unsigned values and architectures where type widths differ.
