# Research: sources/newlib-cygwin/newlib/libc/stdlib/wctomb_r.c

## Purpose
Implements reentrant wide-character-to-multibyte conversion backends for ASCII, UTF-8, optional Japanese encodings, ISO-8859 variants, and Windows code pages.

## Important APIs/Data Structures
`_wctomb_r` dispatches through `__WCTOMB`; backend functions include `__ascii_wctomb`, `__utf8_wctomb`, optional `__sjis_wctomb`, `__eucjp_wctomb`, `__jis_wctomb`, `__iso_wctomb`, and `__cp_wctomb` returning `wctomb_p` dispatch entries.

## Control Flow
The public reentrant wrapper delegates to the locale-selected converter. ASCII validates single-byte range. UTF-8 emits one to four bytes and stores UTF-16 surrogate state in `mbstate_t`. JIS can emit escape sequences for state switches. Table-based ISO/code-page paths reverse-map Unicode code points into single-byte encodings.

## Dependencies
Includes `<errno.h>`, `<stdlib.h>`, `<string.h>`, `<wchar.h>`, `<locale.h>`, `mbctype.h`, and `local.h`; uses `_REENT_ERRNO`, `mbstate_t`, charset validation macros, and generated conversion tables when enabled.

## Integration Points
Called by public `wctomb`, by `wctob`, and by locale machinery through `__WCTOMB`; it is the central conversion backend for multibyte-capable builds.

## Risks
State handling is subtle for UTF-16 surrogate pairs and JIS mode switches; invalid code points must set `EILSEQ`; optional charset tables must match the indices used by dispatch helpers.

## Test/Build Signals
Build signals depend on `_MB_CAPABLE` and extended charset macros. Runtime tests should cover NULL destination, ASCII bounds, UTF-8 boundary values, surrogate pairs on 16-bit `wchar_t`, invalid characters, and table-backed locales.

## Source Notes
This report is based only on `sources/newlib-cygwin/newlib/libc/stdlib/wctomb_r.c` from work item `group_006663`. The source has 654 line(s); extracted symbols: `_wctomb_r`, `__ascii_wctomb`, `__utf8_wctomb`, `__sjis_wctomb`, `__eucjp_wctomb`, `__jis_wctomb`, `___iso_wctomb`, `__iso_wctomb`, `___cp_wctomb`, `__cp_437_wctomb`, `__cp_720_wctomb`, `__cp_737_wctomb`.
