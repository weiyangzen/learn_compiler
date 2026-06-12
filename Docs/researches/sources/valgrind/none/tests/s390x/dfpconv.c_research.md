# Research: sources/valgrind/none/tests/s390x/dfpconv.c

## Purpose
This file tests older s390x DFP conversion instructions between 64-bit integers and 64/128-bit decimal floating point values. It sweeps many rounding-mode values and captures condition codes for DFP-to-integer conversions.

## Important APIs/Data Structures
`DO_PRINT_I2D` converts a `long` integer to a DFP value and prints raw result bytes. `DO_PRINT_D2I` converts a DFP value to `long`, captures `cc`, and prints the integer result. Arrays `d64_vals` and `d128_vals` provide representative decimal encodings including fractional values, large exponents, and decimal min/max encodings. Opcode macros `CGDTRA`, `CGXTRA`, `CDGTRA`, and `CXGTRA` return raw opcode strings.

## Control Flow
`main()` first tests `CXGTRA` integer-to-decimal128 conversion with rounding mode 0. It then repeats integer-to-decimal64 and decimal-to-integer conversions for rounding modes 1 and 3 through 15, intentionally omitting modes 0 and 2 where the current DFP rounding mode is selected.

## Dependencies
It depends on `dfp_utils.h` and `<stdio.h>`. It uses `.insn rrf` and s390x DFP conversion instructions.

## Integration Points
The file validates Valgrind's conversion helpers for integer/DFP boundaries, rounding, overflow/out-of-range condition-code behavior, and exact raw DFP encodings.

## Risks
The integer source type is `long`, so assumptions match 64-bit s390x. The value arrays are raw encodings; comments must remain aligned with the intended numeric values. Output volume is moderate and stdout-sensitive.

## Test/Build Signals
Successful output shows stable conversion lines for every rounding mode and DFP value, with expected `cc` values for DFP-to-integer conversions.
