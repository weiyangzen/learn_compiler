# Research: sources/uclibc-ng/libc/misc/wchar/wchar.c

## Purpose

`wchar.c` is uClibc-ng's multi-source implementation for wide-character and multibyte conversion, display width, and a compact `iconv` implementation. Thin wrappers define `L_*` selectors so this shared file emits one API per object.

## Important APIs and Data Structures

Important APIs include `btowc`, `wctob`, `mbsinit`, `mbrlen`, `mbrtowc`, `wcrtomb`, `mbsrtowcs`, `mbsnrtowcs`, `wcsrtombs`, `wcsnrtombs`, `_wchar_utf8sntowcs`, `_wchar_wcsntoutf8s`, `wcwidth`, `wcswidth`, `iconv_open`, `iconv`, `and iconv_close. Important data structures include mbstate_t`, `wchar_t`, `locale encoding tables from __UCLIBC_CURLOCALE`, `UTF-8 width tables`, `and _UC_iconv_t` for conversion state.

## Control Flow

The conversion flow branches on the active encoding: 7-bit C/POSIX, optional 8-bit locale tables, or UTF-8. `mbrtowc` handles reset and incomplete sequences, delegating UTF-8 decoding to `_wchar_utf8sntowcs`; `wcrtomb` and `wcsnrtombs` encode via `_wchar_wcsntoutf8s` or locale tables. Width functions validate code points, reject controls, and use compact tables for Unicode widths. `iconv` finds named codesets, manages BOM/endian state, and converts buffers through internal wide-character intermediates.

## Dependencies

Dependencies include `<wchar.h>`, `<locale.h>`, `<errno.h>`, `<stdint.h>`, `<limits.h>`, `<bits/uClibc_uwchar.h>`, `and locale data macros. Feature gates include __UCLIBC_HAS_LOCALE__`, `__CTYPE_HAS_UTF_8_LOCALES`, `__CTYPE_HAS_8_BIT_LOCALES`, `WCHAR_MAX`, `and the selected L_*` macro.

## Integration Points

This is the shared engine behind the individual `libc/misc/wchar/*.c` selector files and behind `<uchar.h>` conversions that delegate through `mbrtowc`/`wcrtomb`. It also supports stdio formatting paths that need byte-count hacks for `%s` and `%ls` precision handling.

## Risks

Risks include complex state-machine behavior for partial UTF-8 input, static fallback `mbstate_t`, explicit comments describing hacks for printf/wprintf length calculation, and compile-time differences across locale configurations. `iconv` adds BOM and endian edge cases, and strict Unicode validation can differ from other libcs.

## Test and Build Signals

Build signals are `UCLIBC_HAS_WCHAR` builds with and without locale, UTF-8, and 8-bit locale support. Test signals should cover reset calls, incomplete and invalid UTF-8, C locale rejection of non-ASCII, 8-bit table conversions, round-trips through `wcsnrtombs`/`mbsnrtowcs`, width calculations, and `iconv` codeset/BOM behavior.
