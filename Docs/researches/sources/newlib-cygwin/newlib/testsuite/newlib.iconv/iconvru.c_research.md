# Research: sources/newlib-cygwin/newlib/testsuite/newlib.iconv/iconvru.c

## Purpose
This test validates Russian Cyrillic `iconv` conversions among enabled ISO-8859-5, KOI8-R, and UTF-8 encodings. It ensures each enabled source converts byte-for-byte into every enabled target reference string.

## Important APIs/Data Structures
Static arrays `iso_8859_5`, `koi8_r`, and `utf8` hold expected byte sequences. `struct iconv_data` records each enabled encoding's byte length, canonical name, and data pointer. `descs` holds conversion descriptors; `ob` is the output buffer.

## Control Flow
The enabled `main` builds all source/destination descriptor pairs with `iconv_open`, loops over them to reset state and convert, validates output length and every output byte, prints success for each pair, and closes all descriptors. Conditional alternate mains skip if iconv or all relevant converters are not available.

## Dependencies
It depends on `<iconv.h>`, `<errno.h>`, `<newlib.h>`, `check.h`, and feature macros such as `_ICONV_FROM_ENCODING_ISO_8859_5`, `_ICONV_FROM_ENCODING_KOI8_R`, and `_ICONV_FROM_ENCODING_UTF_8`.

## Integration Points
The test is a newlib iconv regression test and is coupled to the configured converter set. It provides non-Japanese multibyte/single-byte coverage alongside `iconvjp.c`.

## Risks
`CONVERSIONS` must remain aligned with the maximum enabled table entries. Strict `sizeof`-based length checks include whatever terminator/reference bytes the arrays define. As with `iconvjp.c`, byte diagnostics may be noisy, but the actual comparison target is correct.

## Test/Build Signals
Passes exit 0 after printing successful conversion pairs. Disabled support exits 0 with a skip message. Runtime conversion errors or byte mismatches call `CHECK(ERROR)` and abort.
