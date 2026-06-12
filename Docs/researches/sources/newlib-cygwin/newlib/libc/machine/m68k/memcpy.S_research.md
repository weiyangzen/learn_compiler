# Research: sources/newlib-cygwin/newlib/libc/machine/m68k/memcpy.S

## Purpose
This m68k file implements the machine-specific `memcpy` libc primitive for newlib, optimized for classic m68k/CPU32-family behavior.

## Important APIs/data structures
The public API is the standard libc `memcpy` symbol. Important data structures are raw byte buffers or null-terminated strings; assembly variants use m68k data/address registers and preserve the C ABI return value.

## Control flow
The routine saves the original destination, aligns the destination when the length is large enough, copies longword chunks with unrolled eight-longword groups where possible, then copies residual words and bytes before returning the saved destination.

## Dependencies
It depends on `m68kasm.h` and GNU assembler m68k syntax.

## Integration points
The file is selected by `newlib/libc/machine/m68k/Makefile.inc` and overrides the generic libc implementation for m68k targets.

## Risks
Risks include assumptions about alignment costs, inline assembly constraints, condition-code clobbers, CPU32-only loop instructions, and exact preservation of ABI registers and return values.

## Test/build signals
Build signals are successful m68k assembly or C compilation and an exported `memcpy` symbol. Tests should cover zero lengths, unaligned addresses, terminators at first/last byte, and CPU32 versus non-CPU32 conditional paths where applicable.
