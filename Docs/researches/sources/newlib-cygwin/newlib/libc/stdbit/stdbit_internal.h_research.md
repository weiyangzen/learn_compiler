# Research: sources/newlib-cygwin/newlib/libc/stdbit/stdbit_internal.h

## Purpose
Provides fallback bit-width macros for the C23 `stdbit` implementation.

## Important APIs/Data Structures
`UCHAR_WIDTH`, `USHRT_WIDTH`, `UINT_WIDTH`, `ULONG_WIDTH`, `ULLONG_WIDTH`, and include guard `STDBIT_INTERNAL_h`.

## Control Flow
The header defines each width macro from the corresponding `sizeof(type) * CHAR_BIT` expression only when the public header has not already supplied it.

## Dependencies
Requires `CHAR_BIT` from `limits.h` to be visible in including translation units.

## Integration Points
Included by every `stdc_*` implementation file to normalize width calculations across targets.

## Risks
If a target has nonstandard integer widths, all builtins and shifts rely on these macros accurately reflecting promoted and storage widths.

## Test/Build Signals
Build signal is successful compilation of all `stdbit` sources. Tests should compare width macros with `sizeof`-derived expectations on each target.
