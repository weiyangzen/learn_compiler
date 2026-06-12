# Research: sources/valgrind/none/tests/s390x/dfpext.c

## Purpose
This file tests additional s390x DFP conversion instructions, including signed and unsigned 32/64-bit integer conversions to and from 64/128-bit decimal floating point values.

## Important APIs/Data Structures
`DO_PRINT_I2D` handles signed 32-bit integer to DFP conversions. `DO_PRINT_L2D` handles unsigned long to DFP conversions. `DO_PRINT_D2I` handles DFP to signed or unsigned integer conversions and captures condition code. `d64_vals` and `d128_vals` contain fractional, large, tiny, and min/max decimal encodings. Opcode macros cover `CLFDTR`, `CLGDTR`, `CLFXTR`, `CLGXTR`, `CFDTR`, `CFXTR`, `CDFTR`, `CXFTR`, `CDLFTR`, `CXLFTR`, `CDLGTR`, and `CXLGTR`.

## Control Flow
`main()` runs conversion forms whose rounding mode is unused, then sweeps rounding modes 1 and 3 through 15 for `CDLGTR` and DFP-to-integer conversions via `DO_D2L`. Each generated call prints input, output, and condition code where applicable.

## Dependencies
It depends on `dfp_utils.h` and `<stdio.h>`, plus s390x assembler support for `.insn rrf` DFP conversion opcodes.

## Integration Points
The file extends Valgrind's DFP conversion coverage to unsigned integer paths and newer opcode forms, checking exact result encodings and condition-code behavior.

## Risks
The use of `unsigned long` assumes 64-bit target width. Rounding modes 0 and 2 are intentionally omitted for current-mode dependence, so coverage avoids environment-sensitive behavior. Raw DFP encodings are endian-sensitive.

## Test/Build Signals
Expected output is a large deterministic conversion matrix. Mismatches identify conversion, rounding, signedness, or condition-code translation problems.
