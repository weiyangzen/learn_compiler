# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/us-ascii.c

## Purpose
Provides a fast, dedicated US-ASCII CES converter instead of routing ASCII through a table-based character set converter. It handles single-byte conversion between bytes and UCS code points.

## Important APIs/data structures
The file exports `_iconv_to_ucs_ces_handlers_us_ascii` and `_iconv_from_ucs_ces_handlers_us_ascii` behind feature macros. No private state is allocated; init and close handlers are `NULL`. The conversion boundary is `0x7f`.

## Control flow
From-UCS conversion rejects any `ucs4_t` above `0x7f`, writes one byte, advances `outbuf`, and decrements `outbytesleft`. To-UCS conversion requires at least one input byte, reads it, rejects bytes above `0x7f`, and advances the input state.

## Dependencies
Depends on `cesbi.h`, `_ansi.h`, `reent.h`, `sys/types.h`, `local.h`, and `ucsconv.h`. It uses only the shared CES handler structures and sentinel values.

## Integration points
The handler tables plug into the UCS-based iconv conversion registry. When ASCII is a target and a source character has no ASCII representation, `ucsconv.c` can replace it with `DEFAULT_CHARACTER` unless NLS conversion requests hard failure.

## Risks
`us_ascii_get_mb_cur_max` returns `2` even though ASCII characters are one byte; consumers relying on this value may overestimate buffer sizes. The from-UCS path assumes the caller already ensured at least one output byte, which is true for the core `ucsconv.c` loop but is an implicit contract.

## Test/build signals
Builds only when `ICONV_TO_UCS_CES_US_ASCII` or `ICONV_FROM_UCS_CES_US_ASCII` is defined. Tests should cover `0x00`, `0x7f`, `0x80`, empty input, conversion to ASCII with non-ASCII input, and replacement behavior through public `iconv`.
