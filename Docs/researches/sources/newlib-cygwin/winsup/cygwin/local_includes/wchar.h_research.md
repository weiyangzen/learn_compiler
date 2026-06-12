# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/wchar.h

Purpose: Extends the system wide-character header with Cygwin locale conversion hooks, UTF-32 `wint_t` string helpers, and path-aware multibyte/wide conversion functions.

Important APIs/data structures: It includes the next `<wchar.h>`, internal locale data, and `<uchar.h>`. `mbtowc_f`/`wctomb_f` function pointer typedefs represent locale conversion routines, with externs for ASCII, UTF-8, ISO, and codepage converters. `__MBTOWC` and `__WCTOMB` access current-locale converters. Helpers include `wcintowcs`, `wirtomb`, `mbrtowi`, `mbsnrtowci`, `wcitoascii`, `wcilen`, `wcichr`, `wcicmp`, `wcincmp`, `wcipcpy`, and `wcipncpy`. Internal C++ declarations expose `sys_wcstombs`, `sys_mbstowcs`, allocation variants, and Unicode string converters.

Control flow: Inline helpers adapt C11 `c32rtomb`/`mbrtoc32` for `wint_t` and implement simple `wint_t` string operations. Internal conversion wrappers choose UTF-8 when the current locale converter is ASCII for system-path conversions, then fill buffers or allocate destination storage.

Dependencies: Depends on newlib locale internals, `struct _reent`, `mbstate_t`, C11 char32 conversion APIs, Cygwin allocation type constants, and NT `UNICODE_STRING` under internal C++ builds.

Integration points: Path conversion, locale handling, filename encoding, `fnmatch`-style broken-input handling, and Windows Unicode API calls use these declarations.

Risks: `wint_t` strings can contain UTF-32 values requiring surrogate pairs when converted to `wchar_t`; callers must size buffers as documented. Broken input behavior in `mbsnrtowci` intentionally copies problematic bytes, which is not standard conversion behavior. Path and non-path conversion variants must be selected correctly.

Test/build signals: Runtime signals include ASCII/UTF-8/codepage conversions, surrogate-pair expansion, broken multibyte input handling, path vs non-path conversion differences, allocation length accounting, and `UNICODE_STRING` length fields.
