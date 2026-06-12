# Research: sources/newlib-cygwin/newlib/libc/include/inttypes.h

## Purpose
This header implements C99 integer format macros and declares maximum-width integer conversion functions.

## Important APIs/data structures
It defines `PRI*` and `SCN*` macros for exact, least, fast, max, and pointer integer types using support macros from `sys/_intsup.h`. It defines `imaxdiv_t` and declares `imaxabs`, `imaxdiv`, `strtoimax`, `strtoumax`, `wcstoimax`, `wcstoumax`, reentrant variants, and BSD locale variants.

## Control flow
There is no runtime flow in the header. Preprocessor logic selects format prefixes based on target integer widths and hides 8-bit scanning macros unless `_WANT_IO_C99_FORMATS` is configured.

## Dependencies
It includes `newlib.h`, `sys/config.h`, `sys/_intsup.h`, `_ansi.h`, `stdint.h`, and `stddef.h` for `wchar_t`; BSD-visible locale variants include `sys/_locale.h`.

## Integration points
Formatted I/O users rely on these macros to match `stdint.h` types. Conversion implementations in libc satisfy the declared functions.

## Risks
Using disabled scanning macros on a build without C99 I/O support can cause undefined behavior, which this header avoids for 8-bit scans. Format prefix correctness is target-ABI sensitive.

## Test/build signals
Compile tests should print and scan every fixed-width type under target configurations. Runtime tests should cover max-width string and wide-string conversions, including locale variants when visible.
