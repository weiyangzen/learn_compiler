# Research: sources/uclibc-ng/include/wchar.h

## Purpose
Declares ISO C99, Unix98, X/Open, and GNU wide-character and multibyte conversion interfaces for uClibc-ng when wide-character support is enabled.

## Important APIs/Data Structures
Defines or imports `wint_t`, `wchar_t`, `mbstate_t`, `WCHAR_MIN`, `WCHAR_MAX`, `and WEOF. Declares wide string/memory APIs (wcscpy`, `wcslen`, `wmemcpy)`, `conversion APIs (btowc`, `mbrtowc`, `wcrtomb`, `mbsrtowcs)`, `numeric conversion APIs (wcstol`, `wcstod`, `locale variants)`, `wide I/O and formatted I/O APIs (fwprintf`, `fgetwc`, `fputws)`, `width/time helpers (wcwidth`, `wcsftime`), and GNU unlocked/copy extensions.

## Control Flow
The file first rejects inclusion when `__UCLIBC_HAS_WCHAR__ is absent`, `supports partial inclusion for __need_mbstate_t`, `then exposes increasingly broad declarations based on __USE_ISOC99`, `__USE_UNIX98`, `__USE_XOPEN`, `__USE_GNU`, `__UCLIBC_HAS_FLOATS`, `and __UCLIBC_HAS_XLOCALE`.

## Dependencies
Depends on `features.h`, `stdio.h for FILE/__FILE`, `stdarg.h`, `stddef.h`, `bits/wchar.h`, `wctype.h in selected X/Open modes`, `and xlocale.h` for locale-specific variants.

## Integration Points
This header is the public declaration point for libc wide-character string, conversion, locale, and stream functions. Hidden prototypes provide internal libc calls with reduced symbol interposition where configured.

## Risks
The partial-include mode around `__need_mbstate_t` is delicate and can conflict with standard headers if changed casually. Locale and float gates must match compiled objects. Cancellation-point comments for stream operations must match implementation behavior.

## Test/Build Signals
Compile matrix should cover wide-char enabled/disabled, C99, Unix98, GNU, xlocale, and float-disabled configurations. Runtime tests should exercise stateful multibyte conversion, wide I/O, wide string operations, and locale variants.
