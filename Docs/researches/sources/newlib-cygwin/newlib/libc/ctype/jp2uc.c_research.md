# Research: sources/newlib-cygwin/newlib/libc/ctype/jp2uc.c

## Purpose
This file translates Japanese wide-character encodings to Unicode for wide ctype and case-conversion logic when wchar_t is not already Unicode.

## Important APIs/Data Structures
Important APIs are _jp2uc(wint_t), _jp2uc_l(wint_t, struct __locale_t *), and _uc2jp_l(wint_t, struct __locale_t *). Internally it defines JP_JIS, JP_SJIS, JP_EUCJP, __jp2uc, and a stub __uc2jp.

## Control Flow
Under _MB_CAPABLE and non-Cygwin builds, _jp2uc_l reads the active locale charset, selects JIS/SJIS/EUCJP conversion, normalizes bytes to EUC-JP indexing, and looks up Unicode values in jp2uc.h tables. _uc2jp_l mirrors the locale switch but currently returns the input through an unimplemented back-conversion stub.

## Dependencies
It depends on newlib.h, _ansi.h, string.h, wctype.h, local.h, locale charset helpers, and the table arrays from jp2uc.h.

## Integration Points
Wide ctype classifiers and towctrans_l use _jp2uc_l/_uc2jp_l through local.h so non-Unicode Japanese locales can share Unicode category and case tables.

## Risks
Back-conversion is explicitly not implemented, which limits correctness for towupper/towlower in Japanese non-Unicode locales. Range checks mix original c and converted bytes in some conditions, making boundary testing important.

## Test/Build Signals
Build signals are compilation only when _MB_CAPABLE and not __CYGWIN__. Runtime signals are Japanese locale tests for JIS, SJIS, and EUCJP code points plus case-conversion round trips where supported.
