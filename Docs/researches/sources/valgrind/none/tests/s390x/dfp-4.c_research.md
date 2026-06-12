# Research: sources/valgrind/none/tests/s390x/dfp-4.c

## Purpose
This file tests DFP width conversions: 32-bit to 64-bit, 64-bit to 128-bit, 64-bit to 32-bit, and 128-bit to 64-bit decimal floating point values.

## Important APIs/Data Structures
`CONV(opc, from, to, val)` emits a raw `rrf` conversion instruction, prints the conversion direction, input bytes, and output bytes. Constants `df_B`, `dd_A`, and `dl_C` provide representative decimal32, decimal64, and decimal128 inputs.

## Control Flow
`main()` invokes `CONV` four times for `LDETR`, `LXDTR`, `LEDTR`, and `LDXTR` opcode encodings. Each call performs one conversion and prints a single result line.

## Dependencies
It depends on `dfp_utils.h` and `<stdio.h>`. It requires assembler support for raw `.insn rrf` DFP load-lengthened and load-rounded forms.

## Integration Points
The file checks Valgrind's DFP conversion translation between decimal formats and the exact result encodings for lengthening and rounding operations.

## Risks
The test uses only one input per conversion direction, so it is a smoke/regression test rather than exhaustive rounding coverage. Raw byte output is representation-sensitive.

## Test/Build Signals
Success is four stable conversion lines. Output mismatches indicate incorrect conversion, rounding, register class handling, or byte representation under translation.
