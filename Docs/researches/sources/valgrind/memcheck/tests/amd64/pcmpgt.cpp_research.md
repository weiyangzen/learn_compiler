# Research: sources/valgrind/memcheck/tests/amd64/pcmpgt.cpp

## Purpose
This C++ regression test checks Memcheck definedness reasoning for signed SIMD greater-than comparisons (`pcmpgtq`, `pcmpgtd`, `pcmpgtw`, `pcmpgtb`) across lane widths.

## Important APIs/Data Structures
`V128` is a union exposing 64-, 32-, 16-, and 8-bit lanes. Template specializations of `cmpGT<T>` execute the relevant instruction. Helpers convert strings with `x` nibbles into values plus V-bit masks and call `VALGRIND_CHECK_VALUE_IS_DEFINED`.

## Control Flow
`main` accepts `amd64` or `x86`, runs 64-bit lane cases only for amd64, and then enumerates 32-, 16-, and 8-bit lane comparisons. Each `doit` case sets V bits, compares vectors, checks whether the result is defined, and prints whether that matched expectation.

## Dependencies
It depends on C++ templates, `<immintrin.h>`, inline SSE assembly, `../../memcheck.h`, and the `filter_pcmpgt` script for output normalization.

## Integration Points
Built by `amd64/Makefile.am` as `pcmpgt`. It validates Memcheck's ability to determine when a signed comparison result is defined despite partially undefined operands.

## Risks
The test is large and table-like; expected results encode subtle signed-range reasoning. Type-name formatting differs by platform and is normalized by the filter.

## Test/Build Signals
Expected stderr reports each comparison and whether undefinedness matched expectation, with Memcheck diagnostics preceding intentionally undefined result uses.
