# Research: sources/newlib-cygwin/newlib/libc/machine/i960/strcspn.S

## Purpose
This Intel i960 assembly file provides the base `strcspn` libc primitive for newlib. It is part of a machine-specific string/memory implementation set derived from Intel routines.

## Important APIs/data structures
Export directives are `.globl _strcspn; .globl __strcspn`. The ABI passes operands and return values through i960 global registers such as g0-g2, with g13/g14 used for return-address and scratch conventions. Important data structures are raw byte buffers, null-terminated strings, and, for setjmp, the target jmp_buf register image. This base variant is shorter and relies on straightforward word and byte loops for the generic i960 path.

## Control flow
It advances through the input string and, for each byte, scans the reject set until either a match or reject-set terminator is found; the difference from the original pointer is the result. This base variant is shorter and relies on straightforward word and byte loops for the generic i960 path.

## Dependencies
It depends on Intel i960 GNU assembler syntax, leaf-procedure conventions, g-register calling conventions, and optional `__PIC`, `__PID`, and `__i960_BIG_ENDIAN__` preprocessing where present.

## Integration points
The integration point is `newlib/libc/machine/i960/Makefile.inc`, which includes both base and `_ca` files in the machine source set. Public and double-underscore entry labels allow the object to satisfy libc calls and internal references.

## Risks
Risks include architecture-specific alignment cases, endian-dependent byte extraction, word fetches beyond the logical byte currently needed, overlap handling where memcpy and memmove share code, and exact C return semantics for bounded string functions. The CA variants have more case labels and therefore a larger maintenance surface.

## Test/build signals
Build signals are successful i960 assembly/preprocessing and visible `_strcspn`/`__strcspn` style symbols as applicable. Behavioral tests should exercise aligned and unaligned pointers, zero counts, early nulls, first/last byte matches, endian configurations, and CA versus non-CA object selection.
