# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/utf-8.c

## Purpose
Implements UTF-8 CES conversion to and from UCS for iconv. This converter intentionally does not interpret a BOM and supports historic UTF-8 lengths up to six bytes for UCS values up to `0x7fffffff`.

## Important APIs/data structures
Exports `_iconv_to_ucs_ces_handlers_utf_8` and `_iconv_from_ucs_ces_handlers_utf_8`. It has no private state, uses `UTF8_MB_CUR_MAX` set to `6`, and communicates errors through shared CES sentinel values.

## Control flow
From-UCS conversion validates the UCS value, selects a byte length from one to six, checks output capacity, emits UTF-8 leading and continuation bytes, then advances output pointers. To-UCS conversion classifies the first byte, checks that enough continuation bytes are present, validates continuation byte shape, reconstructs the UCS value, rejects overlong forms and invalid scalar ranges, and advances input pointers.

## Dependencies
Depends on `cesbi.h`, `_ansi.h`, `reent.h`, `sys/types.h`, `local.h`, and `ucsconv.h`. It does not use locale or allocation support.

## Integration points
The handler tables are selected by `ucsconv.c` for normalized `utf_8` names. Public `iconv` maps `ICONV_CES_BAD_SEQUENCE` to `EINVAL`, `ICONV_CES_INVALID_CHARACTER` to `EILSEQ`, and target-side unrepresentable characters to replacement behavior unless fail mode is requested.

## Risks
Six-byte UTF-8 is obsolete relative to modern Unicode, so interoperability with strict UTF-8 consumers can be surprising. `convert_to_ucs` reads `in[0]` before checking `*inbytesleft`, relying on the higher-level caller to avoid zero-length calls. All invalid byte sequences collapse to the same sentinel categories, so diagnostics are coarse.

## Test/build signals
Builds only with the UTF-8 feature macros. Good tests include one through six byte encodings, overlong forms, stray continuation bytes, truncated multi-byte input, surrogate and noncharacter rejection, and public iconv error mapping for `EILSEQ`, `EINVAL`, and `E2BIG`.
