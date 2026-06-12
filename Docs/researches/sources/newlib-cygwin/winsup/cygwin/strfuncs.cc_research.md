# Research: sources/newlib-cygwin/winsup/cygwin/strfuncs.cc

## Purpose
This file provides Cygwin-specific string, path-character, Unicode, multibyte, case-folding, and codepage conversion helpers. It bridges POSIX byte strings, Windows UTF-16 strings, invalid filename character encoding, and newlib multibyte APIs.

## Important APIs/data structures
- Path character transforms: `transform_chars`, `transform_chars_af_unix`, `tfx_chars`, and `tfx_rev_chars`.
- Unicode conversion helpers: `wcintowcs`, `c32rtomb`, `c16rtomb`, `c8rtomb`, `mbrtoc32`, `mbrtoc16`, `mbrtoc8`, and `mbsnrtowci`.
- Codepage conversion hooks: `__sjis_wctomb`, `__eucjp_wctomb`, `__gbk_wctomb`, `__gb18030_wctomb`, `__kr_wctomb`, `__big5_wctomb`, and corresponding `*_mbtowc` functions.
- Cygwin system conversions: `_sys_wcstombs`, `_sys_wcstombs_alloc`, `_sys_mbstowcs`, and `sys_mbstowcs_alloc`.
- Case and path utilities: `strccpy`, `cygwin_wcscasecmp`, `cygwin_wcsncasecmp`, `cygwin_strcasecmp`, `cygwin_strncasecmp`, `strlwr`, `strupr`, `backslashify`, `slashify`, and `RtlInt64ToHexUnicodeString`.
- Lookup tables: `case_folded_lower`, `case_folded_upper`, and `isalpha_array`.

## Control flow
Path conversion maps Windows-invalid ASCII filename characters into the Unicode private-use range `U+F0xx`; reverse conversion maps private-use values back to bytes when returning POSIX paths. `_sys_wcstombs` converts UTF-16 to the active multibyte charset, preserving invalid path bytes and encoding unrepresentable characters as ASCII CAN plus UTF-8. `_sys_mbstowcs` performs the inverse, recognizing CAN-prefixed UTF-8 escapes and mapping invalid byte sequences into private-use codepoints.

The C11/C23 conversion routines handle UTF-8/UTF-16/UTF-32 state machines, surrogate pairs, incomplete sequences, and `mbstate_t` storage. The Japanese, Chinese, Korean, and Big5 conversion hooks use Windows `WideCharToMultiByte` and `MultiByteToWideChar`, with special handling for eucJP JIS-X-0212 and GB18030 surrogate pairs. Case-insensitive comparisons convert to `UNICODE_STRING` and delegate case folding to NT runtime comparison.

## Dependencies
The file depends on newlib reentrancy state, active multibyte conversion function pointers/macros, Windows NLS APIs, NT Unicode APIs, Cygwin heap allocation, path/fhandler/cygheap headers, errno handling, and Windows UTF-16 conventions.

## Integration points
These helpers are used throughout path conversion, fhandler logic, console handling, string comparison, formatting, and Windows API boundary code. The private-use encoding is a core Cygwin path compatibility contract: it preserves POSIX filenames that cannot be represented directly as Win32 filename characters.

## Risks
Conversion state machines are easy to break around incomplete multibyte sequences, surrogate pairs, invalid bytes, and buffer length semantics. `_sys_wcstombs` has three distinct return-value modes depending on destination and length. The CAN escape scheme must remain symmetric with `_sys_mbstowcs`. Windows codepage behavior is imperfect for eucJP and GB18030, so local compensation must be retained. Case-insensitive behavior follows Windows Unicode semantics, not necessarily bytewise POSIX locale semantics.

## Test/build signals
Tests should cover invalid Windows filename characters, private-use round trips, AF_UNIX pathname transforms, unrepresentable wide characters, invalid multibyte bytes, CAN escape decoding, UTF-8/16/32 conversions including surrogate pairs and incomplete sequences, SJIS/eucJP/GBK/GB18030/Korean/Big5 conversion success and failure, case-insensitive comparisons, `strlwr`/`strupr`, path slash conversion, and allocation helpers. Build signals include correct newlib conversion macro definitions and Windows NLS API availability.
