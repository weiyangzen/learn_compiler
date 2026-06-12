# Research: sources/valgrind/none/tests/s390x/pfpo.c

## Purpose
`pfpo.c` tests Perform Floating-Point Operation conversions between binary floating-point and decimal floating-point formats.

## Important APIs/Data Structures
It defines PFPO function-code constants, representative input arrays for f32/f64/f128 and d32/d64/d128, the `PFPO` execution macro, and `TEST_TO_DEC`/`TEST_FROM_DEC` conversion loops. DFP punning types and printers come from `dfp_utils.h`.

## Control Flow
`main` first probes one valid and one invalid function code, then iterates rounding-code values except the reserved middle range and performs all BFP-to-DFP and DFP-to-BFP size combinations over three representative values each.

## Dependencies
It depends on `dfp_utils.h`, standard I/O, floating register constraints, fixed registers 0/1, and raw `.insn e,0x010a` PFPO encoding.

## Integration Points
This is a high-coverage none-tool regression for PFPO emulation, decimal floating formats, return codes, and condition codes.

## Risks
Long double and decimal floating representations are platform-specific. Manual function-code constants must match architecture definitions, and output volume is substantial.

## Test/Build Signals
Successful output includes PFPO probe lines and conversion lines with result values, return codes, and condition codes for each rounding mode.
