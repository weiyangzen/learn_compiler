# Research: sources/newlib-cygwin/newlib/libm/test/dvec.c

## Purpose

`dvec.c` is a data fixture file for decimal conversion tests. It enumerates many `double` values with expected `ecvt`, `fcvt`, and `gcvt`-style outputs so the conversion helpers can be checked across a broad range of magnitudes and precisions.

## Important APIs/Data Structures

- `ddouble_type ddoubles[]` is the only data structure defined by the file.
- Each record begins with `__LINE__` for diagnostics, followed by a source `double`, expected digit strings, precision values, decimal-point positions, signs, and expected `g`-style strings.
- The table includes very small values, large values, ordinary fixed-format values, and cases whose expected `gcvt` output is an empty string.
- The final `0,` sentinel terminates the array for whichever test harness consumes it.

## Control Flow

This file has no executable control flow. A conversion test driver is expected to iterate through `ddoubles` until the sentinel, call the conversion routines under test with the encoded value and precision fields, then compare the returned strings, decimal-point metadata, and sign metadata against each row.

## Dependencies

The file includes `test.h`, which must define `ddouble_type` and the consumer-side table layout. It indirectly depends on conversion routines such as those in `dcvt.c` or equivalent libc/newlib functions, but it does not call them directly.

## Integration Points

`ddoubles` integrates with the libm test harness's decimal-conversion tests. The `__LINE__` fields provide row-level failure locations. The table is naturally paired with `dcvt.c`, whose `fcvtbuf`, `ecvtbuf`, and `gcvt` behavior can be compared against these expected records.

## Risks

The record format is dense and positional, so adding, removing, or reordering fields can silently corrupt all following expectations. Expected strings encode specific rounding and formatting policies; a standards-conforming but differently formatted conversion implementation may fail these tests. The table depends on `double` literals being parsed consistently enough by the compiler to reproduce the intended binary values.

## Test/Build Signals

Build signals include successful compilation with `test.h` and correct `ddouble_type` field compatibility. Runtime signals include full table traversal to the sentinel and exact matches for digit strings, decimal-point values, sign flags, and `gcvt` output across the varied magnitude range.
