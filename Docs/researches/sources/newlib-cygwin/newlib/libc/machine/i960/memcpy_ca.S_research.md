# Research: sources/newlib-cygwin/newlib/libc/machine/i960/memcpy_ca.S

## Purpose
This Intel i960 assembly file provides the CA-tuned `memcpy` libc primitive for newlib. It is part of a machine-specific string/memory implementation set derived from Intel routines.

## Important APIs/data structures
Export directives are `.globl _memmove, _memcpy; .globl __memmove, __memcpy`. The ABI passes operands and return values through i960 global registers such as g0-g2, with g13/g14 used for return-address and scratch conventions. Important data structures are raw byte buffers, null-terminated strings, and, for setjmp, the target jmp_buf register image. This `_ca` variant has expanded alignment case labels and uses double-word extraction/prefetch patterns to optimize Intel i960 CA behavior.

## Control flow
It aliases memcpy and memmove entry points, decides whether backward copying is required for overlap, then copies by alignment cases, word loops, and residual byte loops while preserving the original destination in g0. This `_ca` variant has expanded alignment case labels and uses double-word extraction/prefetch patterns to optimize Intel i960 CA behavior.

## Dependencies
It depends on Intel i960 GNU assembler syntax, leaf-procedure conventions, g-register calling conventions, and optional `__PIC`, `__PID`, and `__i960_BIG_ENDIAN__` preprocessing where present.

## Integration points
The integration point is `newlib/libc/machine/i960/Makefile.inc`, which includes both base and `_ca` files in the machine source set. Public and double-underscore entry labels allow the object to satisfy libc calls and internal references.

## Risks
Risks include architecture-specific alignment cases, endian-dependent byte extraction, word fetches beyond the logical byte currently needed, overlap handling where memcpy and memmove share code, and exact C return semantics for bounded string functions. The CA variants have more case labels and therefore a larger maintenance surface.

## Test/build signals
Build signals are successful i960 assembly/preprocessing and visible `_memcpy`/`__memcpy` style symbols as applicable. Behavioral tests should exercise aligned and unaligned pointers, zero counts, early nulls, first/last byte matches, endian configurations, and CA versus non-CA object selection.
