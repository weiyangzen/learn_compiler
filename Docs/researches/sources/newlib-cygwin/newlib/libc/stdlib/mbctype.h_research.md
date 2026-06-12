# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbctype.h

## Purpose

`mbctype.h` defines byte-classification macros for multibyte encodings used by the stdlib conversion backend.

## Important APIs/Data Structures

- `ESC_CHAR` names the escape byte used by stateful encodings.
- `_issjis1`, `_issjis2`, `_iseucjp1`, `_iseucjp2`, and `_isjis` classify Shift-JIS, EUC-JP, and JIS byte ranges.

## Control Flow

There is no runtime control flow; the macros expand to range checks used by conversion functions.

## Dependencies

The header is self-contained and is included by `mbtowc_r.c` for locale-specific multibyte decoding.

## Integration Points

Encoding-specific decoders use these predicates to decide how many bytes are required and whether a sequence is valid.

## Risks

- Range-check mistakes can accept invalid byte sequences or reject valid characters.
- Macros evaluate their argument directly, so callers should avoid side-effecting expressions.

## Test/Build Signals

Unit tests should exercise every boundary byte for Shift-JIS, EUC-JP, and JIS ranges, including just-below and just-above values.
