# Research: sources/valgrind/none/tests/s390x/dfp-3.c

## Purpose
This file tests s390x DFP value comparison and exponent comparison for 64-bit and 128-bit decimal values. It covers equal, less-than, greater-than, infinity, and NaN cases.

## Important APIs/Data Structures
`COMPARE(opc, v1, v2, type)` emits a raw `rre` compare opcode, captures `cc`, prints the first operand bytes, a relation symbol derived from `cc`, the second operand bytes, and the numeric condition code. Constants define decimal infinity, NaN, and two finite values for both `pun_d64` and `pun_d128`.

## Control Flow
`main()` runs four sections: `cdtr`, `cxtr`, `cedtr`, and `cextr`. Each section compares matching finite values, ordered finite values in both directions, infinity with NaN, infinity with itself, and NaN with itself.

## Dependencies
It depends on `dfp_utils.h` and `<stdio.h>`. The opcodes are embedded as strings and require s390x DFP compare instruction support.

## Integration Points
The file validates Valgrind's DFP compare and exponent-compare condition-code behavior, including unordered comparisons involving NaNs.

## Risks
The printed relation is entirely condition-code-derived; an unexpected `cc` outside 0-3 would silently skip relation text. Byte output depends on target endianness and union representation.

## Test/Build Signals
Expected runtime output is grouped by opcode with stable relation symbols and `cc` values. NaN comparisons are important signals for unordered handling.
