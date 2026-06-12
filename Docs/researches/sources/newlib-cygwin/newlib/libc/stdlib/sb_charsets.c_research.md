# Research: sources/newlib-cygwin/newlib/libc/stdlib/sb_charsets.c

## Purpose
Provides optional single-byte charset conversion tables and charset-name index helpers for multibyte-capable Newlib builds.

## Important APIs/Data Structures
Under `_MB_EXTENDED_CHARSETS_ISO`, defines `wchar_t __iso_8859_conv[14][0x60]` plus ISO index helpers. Under `_MB_EXTENDED_CHARSETS_WINDOWS`, defines `wchar_t __cp_conv[27][0x80]` plus Windows codepage helpers. Also contains `__micro_atoi`.

## Control Flow
Most content is static lookup data. Helper functions parse numeric suffixes from charset names, map supported ISO or CP values to table indexes, and return indexes used by locale conversion code.

## Dependencies
Includes `<newlib.h>` and `<wchar.h>`. All meaningful content is gated by `_MB_CAPABLE` and extended charset feature macros.

## Integration Points
Consumed by locale/multibyte conversion routines that translate ISO-8859 and Windows codepage bytes to Unicode code points.

## Risks
Table accuracy is critical and hard to audit manually. Unsupported charset suffixes must fail cleanly; sentinel/private values in tables need matching conversion logic.

## Test/Build Signals
Build matrix should cover no multibyte, ISO-only, Windows-only, and both-table configurations. Tests should validate representative bytes for each supported charset index.
