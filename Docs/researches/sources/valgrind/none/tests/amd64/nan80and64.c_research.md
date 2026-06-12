# Research: sources/valgrind/none/tests/amd64/nan80and64.c

## Purpose

This test validates conversions between 64-bit double NaNs and 80-bit x87 extended-precision NaNs. It focuses on canonical quiet NaN forms and also records behavior for signaling NaNs.

## Important APIs/Data Structures

The file defines `UChar` byte arrays for reference qNaN and sNaN encodings in 64-bit and 80-bit formats. `do_64_to_80` uses `fldl` followed by `fstpt`; `do_80_to_64` uses `fldt` followed by `fstpl`. `print64` and `print80` display byte arrays in most-significant-byte-first order.

The helper functions `rev64` and `rev80` reverse initially human-readable big-endian constants into the little-endian memory layout expected by x87 loads and stores.

## Control Flow

`main` prepares positive qNaN/sNaN references, reverses them to memory order, allocates a 10-byte result buffer, then performs two passes. Each pass converts qNaN64 to qNaN80, sNaN64 to sNaN80, qNaN80 to qNaN64, and sNaN80 to sNaN64, printing source and destination encodings. At the end of the first pass it flips the sign bit in all references, so the second pass tests negative NaNs.

## Dependencies

The test depends on `<assert.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, GNU inline assembly, and x87 floating-point instructions. It also depends on platform byte order matching the explicit reversal logic.

## Integration Points

This executable integrates with Valgrind's amd64 floating-point tests and expected stdout. It targets x87 load/store conversion behavior that can affect language runtimes and browser engines when NaN payloads are moved between double and extended precision.

## Risks

NaN canonicalization is architecture- and implementation-sensitive, especially for signaling NaNs, which the file comments note are less clearly specified. Incorrect x87 tag/state handling, sign-bit preservation, byte order, or quiet/signaling bit conversion can alter output. The test uses raw bytes, so expected output is strict.

## Test/Build Signals

Passing output consists of stable printed hex encodings for positive and negative qNaN/sNaN conversions. Differences in only the top byte indicate sign/exponent handling; differences in significand bytes indicate canonicalization or payload conversion regressions.
