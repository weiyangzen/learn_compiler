# Research: sources/valgrind/none/tests/s390x/dfptest.c

## Purpose
This file tests DFP test-data-class and test-data-group instructions for decimal32, decimal64, and decimal128 values. It checks how class/group masks map to condition codes for zeros, finite nonzeros, infinities, and NaNs.

## Important APIs/Data Structures
Arrays `d32_vals`, `d64_vals`, and `d128_vals` hold positive/negative zero, positive/negative finite, positive/negative infinity, and positive/negative NaN encodings. `TEST(opcode, ty, n)` executes an `rxe` raw opcode against each value using a single mask bit and prints the resulting condition code digit.

## Control Flow
`main()` loops over the rightmost 12 mask bits. For each bit it runs `TDCXT`, `TDGXT`, `TDCDT`, `TDGDT`, `TDCET`, and `TDGET` in that order, then prints a newline. Each row is a compact condition-code signature across all value classes and formats.

## Dependencies
It depends on `dfp_utils.h` and `<stdio.h>`. The file uses `.insn rxe` DFP test instructions and requires s390x DFP support.

## Integration Points
The file validates Valgrind's DFP data classification/grouping helpers and mask interpretation for all supported DFP widths.

## Risks
Output is intentionally compact, so failures require correlating row/column positions with mask bits and value arrays. Only predefined class representatives are tested.

## Test/Build Signals
Successful runtime emits 12 lines of condition-code digits. Any row mismatch points to mask decoding, DFP class recognition, or condition-code translation errors.
