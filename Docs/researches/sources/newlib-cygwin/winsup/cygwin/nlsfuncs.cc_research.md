# Research: sources/newlib-cygwin/winsup/cygwin/nlsfuncs.cc

## Purpose

`nlsfuncs.cc` bridges POSIX/newlib locale behavior to Windows National Language Support (NLS). It translates POSIX locale names into Windows RFC 5646 locale names, populates newlib locale category structures from `GetLocaleInfoEx`, and implements collation, transformation, charset selection, locale alias lookup, and process-internal charset refresh. It lets Cygwin expose POSIX APIs such as `setlocale`, `strcoll`, `wcsxfrm`, and locale-aware glob/range matching while using Windows locale data where possible and static Cygwin tables where Windows is incomplete or incompatible.

## Important APIs and Data Structures

- Locale-name resolution helpers: `resolve_locale_proc`, `resolve_locale_name`, and `__get_rfc5646_from_locale` convert POSIX names like `ll_TT.codeset@modifier` to Windows language tags, with explicit Linux/Cygwin compatibility overrides for locales such as `ber_DZ`, `sr_RS`, `mn_CN`, and script modifiers such as `@latin`, `@cyrillic`, `@devanagari`, and `@adlam`.
- Conversion helpers: `lc_wcstombs` and `lc_mbstowcs` wrap newlib conversion callbacks and deliberately tolerate invalid characters by skipping or replacing them, except when `return_invalid` is requested.
- Locale buffer management: `rebase_locale_buf` and `shrink_locale_buf` compact category buffers and adjust internal pointers in `lc_*_T` structs after allocation.
- Category loaders: `__set_lc_time_from_win`, `__set_lc_ctype_from_win`, `__set_lc_numeric_from_win`, `__set_lc_monetary_from_win`, and `__set_lc_messages_from_win` populate newlib category structures and return newly allocated backing buffers through `lc_*_buf`.
- Collation entry points: `__collate_load_locale`, `wcscoll_l`, `wcscoll`, `strcoll_l`, `strcoll`, `wcsxfrm_l`, and `strxfrm_l` use Windows `CompareStringEx` and `LCMapStringEx` for non-C locales.
- Pattern/range helpers: `__wcollate_range_cmp`, `__wscollate_range_cmp`, `is_unicode_equiv`, `is_unicode_coll_elem`, and `next_unicode_char` support glob, fnmatch, and regex collation semantics using Unicode decomposition and static collating-element tables.
- Charset helpers: `__set_charset_from_locale`, `__eval_codepage_from_internal_charset`, `__set_locale_from_locale_alias`, `internal_setlocale`, and `initial_setlocale` coordinate default codeset selection and Cygwin's internal multibyte conversion state.
- Static locale tables from included generated headers (`lc_msg.h`, `lc_era.h`, `lc_collelem.h`, `lc_def_codesets.h`) fill gaps in Windows data and define compatibility behavior.

## Control Flow

Locale loading starts by resolving the POSIX locale name. `__get_rfc5646_from_locale` strips charset/modifier portions, treats `C`/`POSIX` as the C locale, converts underscores to RFC 5646 dashes, checks override tables, enumerates Windows locales when `ResolveLocaleName` is too permissive, and applies supported script-changing modifiers.

Each category loader then follows the same broad pattern: resolve locale, fast-return for plain `C` with ASCII where possible, allocate a category-specific buffer, optionally copy the C locale template, fetch Windows values, convert wide strings through the supplied `wctomb` callback, set `codeset`, and shrink the buffer. `LC_TIME` has the richest flow: it searches `lc_era`, works around Windows Japanese/Korean abbreviated-month bugs, generates POSIX strftime formats from Windows date/time formats, and appends era and alternate-digit data if available. Numeric and monetary loaders translate Windows grouping and patch known locale-specific separator mismatches for `fa_IR` and `ps_AF`.

Collation setup stores a small `lc_collate_T` object containing the Windows locale name, conversion callback, and codeset. String comparison converts multibyte input to wide strings and calls `CompareStringEx`; transformation calls `LCMapStringEx` to obtain Windows sort keys. The C locale bypasses Windows and uses direct byte/wide string comparison or copying.

At process startup, `initial_setlocale` temporarily reads locale settings from the environment and calls `internal_setlocale`. Later explicit `internal_setlocale` calls compare the active global locale conversion callback with `cygheap->locale.mbtowc`, convert `PATH` and cwd through the old charset, replace the internal converter, then rebuild cwd and `PATH` in the new charset.

## Dependencies

- Windows NLS APIs: `EnumSystemLocalesEx`, `ResolveLocaleName`, `GetLocaleInfoEx`, `CompareStringEx`, `LCMapStringEx`, and `FoldStringW`.
- Newlib locale structures and callbacks: `lc_time_T`, `lc_ctype_T`, `lc_numeric_T`, `lc_monetary_T`, `lc_messages_T`, `lc_collate_T`, `__locale_t`, `wctomb_p`, and `mbtowc_p`.
- Cygwin runtime state: `cygheap`, `cwdstuff`, `tmp_pathbuf`, internal conversion functions such as `sys_mbstowcs`, `_sys_mbstowcs`, `sys_wcstombs`, and locale hooks such as `__get_current_locale`, `__get_global_locale`, and `__locale_charset`.
- Generated/static locale compatibility tables in `lc_msg.h`, `lc_era.h`, `lc_collelem.h`, and `lc_def_codesets.h`.
- Standard C allocation/string APIs and Cygwin errno helpers.

## Integration Points

- Newlib calls the `__set_lc_*_from_win` functions from category-specific locale loaders and calls `__collate_load_locale` for `LC_COLLATE`.
- POSIX APIs exported by Cygwin/newlib, including `strcoll`, `wcscoll`, `strxfrm`, `wcsxfrm`, and locale-aware glob/regex helper APIs, rely on this file for runtime behavior.
- Terminal setup uses `__eval_codepage_from_internal_charset` to choose a Windows console code page matching Cygwin's internal charset rather than the locale's default Windows ANSI page.
- `__set_locale_from_locale_alias` integrates with `/usr/share/locale/locale.alias` from gettext when a requested locale is not directly valid.
- `internal_setlocale` integrates with `path.cc` cwd handling and environment management because changing the internal charset changes how POSIX paths and `PATH` are encoded.

## Risks

- Windows locale data intentionally differs from glibc/newlib in places; the file contains several overrides and workarounds, so missing a new incompatibility can cause observable formatting or charset mismatches.
- Buffer sizing is manual and category structures store many interior pointers into movable buffers; failures to rebase pointers after growth/shrink would corrupt locale data.
- `lc_wcstombs` silently skips invalid wide characters for Linux-like behavior in many paths, which can hide lossy conversions and affect displayed locale strings or sort keys.
- Locale-name resolution avoids over-permissive `ResolveLocaleName`, but its own territory/script matching depends on Windows locale enumeration format and uppercase-territory assumptions.
- Collation uses Windows sort semantics, while file matching helpers add extra case checks in some paths to avoid Windows case-insensitive behavior; regressions can affect glob, regex, and filename matching.
- `internal_setlocale` mutates `PATH` and cwd representations during charset switches; incomplete conversion could leave process state inconsistent with the active locale.

## Test/Build Signals

- Build coverage must include this file with the generated locale headers available and Windows NLS constants/APIs declared.
- Locale tests should cover POSIX-to-Windows locale resolution, invalid locale rejection, script modifiers, C locale fast paths, and default charset selection.
- Category tests should exercise `LC_TIME`, `LC_NUMERIC`, `LC_MONETARY`, `LC_MESSAGES`, and `LC_CTYPE` through `setlocale`, `nl_langinfo`, `localeconv`, `strftime`, and conversion-sensitive charsets.
- Collation tests should cover `strcoll`, `wcscoll`, `strxfrm`, `wcsxfrm`, bracket/range matching in glob/fnmatch/regex, surrogate-pair code points, equivalence classes, and collating elements.
- Regression signals include Windows-version-specific failures in Japanese/Korean month names, Persian/Pashto separators, CJK modifiers, locale alias lookup, and `PATH`/cwd preservation after locale changes.
