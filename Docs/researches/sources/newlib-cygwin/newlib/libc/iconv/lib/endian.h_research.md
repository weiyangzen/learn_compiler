# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/endian.h

## Purpose
Defines byte-order conversion macros used by iconv CES converters for 16-bit and 32-bit code units.

## Important APIs/data structures
Macros include `ICONV_BETOHS`, `ICONV_BETOHL`, `ICONV_LETOHS`, `ICONV_LETOHL`, and host-to-endian aliases `ICONV_HTOBES`, `ICONV_HTOBEL`, `ICONV_HTOLES`, and `ICONV_HTOLEL`.

## Control flow
The preprocessor selects little-endian or big-endian implementations from `BYTE_ORDER`. On unknown byte order it emits a compile-time error.

## Dependencies
Depends on `sys/param.h` for `BYTE_ORDER`, `LITTLE_ENDIAN`, and `BIG_ENDIAN`.

## Integration points
Used by UCS-4 and UTF-16 CES converters to serialize and parse code units. Any other fixed-width CES can use the same macro vocabulary.

## Risks
The macros evaluate their argument multiple times in byte-swap cases, so callers should pass simple values rather than expressions with side effects. They assume 16-bit and 32-bit integer widths matching `ucs2_t` and `ucs4_t`.

## Test/build signals
Build signals include successful compilation on both little-endian and big-endian targets. Unit tests should verify known byte-swapped values such as `0x1234` and `0x12345678`.
