# Research: sources/uclibc-ng/libc/stdio/_store_inttype.c

## Purpose
Stores numeric conversion results into pointers with scanf/printf `%n` length modifiers.

## Important APIs/Data Structures
`_store_inttype(void *dest, int desttype, uintmax_t val)` writes char, short, int, long, or long long-sized destinations.

## Control Flow
It selects the destination type by printf flags and writes the value through the corresponding unsigned pointer type.

## Dependencies
Depends on `_stdio.h`, `<printf.h>`, and integer limit macros.

## Integration Points
Used by `_scanf.c` for numeric scan results and by `_vfprintf.c` for `%n` output counts.

## Risks
Pointer type and length modifier mismatches can corrupt caller memory; signedness relies on representation-compatible assignment.

## Test/Build Signals
Tests should cover `%hhn`, `%hn`, `%n`, `%ln`, `%lln` and scanf stores for each integer length.
