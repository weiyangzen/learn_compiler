# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/utf-16.c

## Purpose
Implements UTF-16, UTF-16BE, and UTF-16LE CES conversion for iconv. Generic `utf_16` detects BOM on input and writes a system-endian BOM on output; explicit endian variants ignore BOM and do not emit one.

## Important APIs/data structures
Exports `_iconv_to_ucs_ces_handlers_utf_16` and `_iconv_from_ucs_ces_handlers_utf_16`. State is a heap `int` containing endian flags plus `UTF16_BOM_WRITTEN`. It uses `ucs2_t` for code units and `ucs4_t` for scalar values.

## Control flow
From-UCS initialization distinguishes explicit endian names from system endian. Conversion rejects invalid scalar values, computes whether a BOM and/or surrogate pair is needed, checks output space, writes a BOM for system-endian mode, then writes either one code unit or a surrogate pair. To-UCS initialization starts explicit variants in a fixed endian state and generic UTF-16 in `UTF16_UNDEFINED`; conversion reads or skips a BOM, defaults to big-endian without a BOM, decodes one code unit or surrogate pair, validates ordering, and advances input.

## Dependencies
Depends on `cesbi.h`, `_ansi.h`, `reent.h`, `stdlib.h`, `string.h`, `wchar.h`, `sys/types.h`, `local.h`, `ucsconv.h`, and `endian.h`. Endian transforms are handled through `ICONV_HTOLES`, `ICONV_HTOBES`, `ICONV_LETOHS`, and `ICONV_BETOHS`.

## Integration points
Used by the UCS-based conversion engine in `ucsconv.c`. Its statefulness is internal to the CES handler; generic `iconv` reset handling can query CES state only if handler slots are populated, and this converter leaves those state slots `NULL`.

## Risks
The output state changes to `UTF16_SYSTEM_ENDIAN | UTF16_BOM_WRITTEN`; subsequent switch cases depend on that exact combined value. Like UCS-4, the file uses direct `ucs2_t *` buffer casts that may be unaligned. The converter rejects `0xfffe` and `0xffff` but otherwise follows Unicode scalar limits for UTF-16.

## Test/build signals
Build coverage depends on UTF-16 feature macros. Tests should cover BOM detection, no-BOM default big-endian input, explicit BE/LE conversions, surrogate pair boundaries around `0x10000` and `0x10ffff`, invalid low/high surrogate order, output too small for BOM plus payload, and repeated output to confirm BOM is emitted only once.
