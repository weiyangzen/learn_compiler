# Research: sources/newlib-cygwin/newlib/libc/machine/m68k/strcpy.c

## Purpose
This m68k file implements the machine-specific `strcpy` libc primitive for newlib, optimized for classic m68k/CPU32-family behavior.

## Important APIs/data structures
The public API is the standard libc `strcpy` symbol. Important data structures are raw byte buffers or null-terminated strings; assembly variants use m68k data/address registers and preserve the C ABI return value.

## Control flow
The C function keeps the original destination, uses inline m68k assembly to move one byte at a time from source to destination, and loops until the copied byte is zero. CPU32 builds can use `dbeq` loop mode to reduce branch cost.

## Dependencies
It depends on `<string.h>`, GCC-style inline assembly constraints, and m68k/CPU32 condition-code behavior.

## Integration points
The file is selected by `newlib/libc/machine/m68k/Makefile.inc` and overrides the generic libc implementation for m68k targets.

## Risks
Risks include assumptions about alignment costs, inline assembly constraints, condition-code clobbers, CPU32-only loop instructions, and exact preservation of ABI registers and return values.

## Test/build signals
Build signals are successful m68k assembly or C compilation and an exported `strcpy` symbol. Tests should cover zero lengths, unaligned addresses, terminators at first/last byte, and CPU32 versus non-CPU32 conditional paths where applicable.
