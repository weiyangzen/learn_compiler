# Research: sources/valgrind/none/tests/s390x/dfp-2.c

## Purpose
This file tests non-basic s390x DFP operations: exponent/significance extraction, exponent insertion, load-and-test, quantize, reround, and significand shift for 64-bit and 128-bit decimal values.

## Important APIs/Data Structures
Macro generators `MAKE_EXTRACT`, `MAKE_INSERT`, `MAKE_LOAD_AND_TEST`, `MAKE_QUANTIZE`, `MAKE_REROUND`, and `MAKE_SHIFT` create typed wrapper functions for specific raw opcodes. `ITERATE_0_15` expands quantize and reround wrappers across all 16 rounding-mode values. Static `pun_d64` and `pun_d128` constants define positive, negative, zero, and scale-sensitive decimal encodings.

## Control Flow
`main()` calls generated wrappers in sections: extract exponent/significance, load-and-test, shift left/right, insert exponent, quantize, and reround. Quantize and reround calls iterate all rounding modes for selected operands.

## Dependencies
The file depends on `dfp_utils.h`, `<stdint.h>`, and `<stdio.h>`. It emits raw `.insn rre`, `.insn rrf`, and `.insn rxf` forms and requires s390x DFP support.

## Integration Points
It provides broad coverage for Valgrind's DFP helper translations beyond arithmetic, especially instructions that modify exponents, test sign/zero class through condition code, or depend on rounding mode fields.

## Risks
The shift helper casts an integer amount to an address-like pointer solely to form the `rxf` displacement operand, which is unusual but intentional for instruction encoding. The generated function count is large and output is highly sensitive to rounding-mode behavior and byte order.

## Test/Build Signals
Successful execution prints raw input/output encodings and condition codes for all generated cases. Build failure indicates missing assembler support for the raw DFP instruction forms.
