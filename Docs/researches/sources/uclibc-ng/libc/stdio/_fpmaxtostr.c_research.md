# Research: sources/uclibc-ng/libc/stdio/_fpmaxtostr.c

## Purpose
Implements conversion of the internal maximum floating type to printf-compatible decimal or hexadecimal text.

## Important APIs/Data Structures
`_fpmaxtostr accepts a stream`, `__fpmax_t`, `printf_info`, and output callback; it handles special values, precision, width, signs, decimal point, grouping, exponent formats, and hex-float formats when enabled.

## Control Flow
The function classifies sign/NaN/Inf/zero, scales by power tables, extracts digit blocks, rounds according to format and precision, then emits padding/prefix/digits/exponent through the callback.

## Dependencies
Depends on `_stdio.h`, `<printf.h>`, `<float.h>`, `<locale.h>`, `_fpmaxtostr.h`, and locale/float feature macros.

## Integration Points
Called from `_vfprintf.c` for all floating conversions in narrow and wide printf paths.

## Risks
This is numerically delicate: rounding, exponent boundaries, long double precision, locale separators, and hex-float support are high-risk areas.

## Test/Build Signals
Tests should include NaN/Inf, signed zero, boundary rounding, `%f/%e/%g/%a`, precision 0 and large precision, width/padding, locale decimal/grouping, and long double builds.
