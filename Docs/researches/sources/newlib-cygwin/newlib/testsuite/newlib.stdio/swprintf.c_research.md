# Research: sources/newlib-cygwin/newlib/testsuite/newlib.stdio/swprintf.c

## Purpose
This test compares wide-character `swprintf` formatting against narrow `snprintf` for a large floating-point value. It ensures `%.*f` precision handling is consistent between narrow and wide stdio.

## Important APIs/Data Structures
Local buffers `cbuf`, `wcbuf`, and `wcbuf2` hold narrow output, wide output, and converted narrow-to-wide output. The test uses `snprintf`, `swprintf`, `mbstowcs`, `wcscmp`, and `CHECK`.

## Control Flow
If `INTEGER_ONLY` or `NO_FLOATING_POINT` is defined, the main body is skipped. Otherwise, `main` formats `1E+30` with precision 3 in both APIs, converts the narrow result to wide characters, and checks that the wide strings match.

## Dependencies
It depends on `<stdio.h>`, `<newlib.h>`, `<stdlib.h>`, `<wchar.h>`, and `check.h`. Floating-point formatting support must be enabled for the substantive check.

## Integration Points
This is a `newlib.stdio` regression test for wide printf. It exercises the shared formatting engine or parity between narrow and wide implementations.

## Risks
When floating-point formatting is disabled, the test exits without checking anything. Locale-dependent formatting could affect decimal output if the environment changes numeric formatting, though the test does not set locale.

## Test/Build Signals
With floating point enabled, success exits 0 after `CHECK(wcscmp(...) == 0)`. A mismatch aborts with a `CHECK` failure.
