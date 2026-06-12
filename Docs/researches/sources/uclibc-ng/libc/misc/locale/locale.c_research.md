# Research: sources/uclibc-ng/libc/misc/locale/locale.c

## Purpose
`locale.c` is the shared multi-call implementation for uClibc locale APIs. Small wrapper files define `L_*` macros and include this file to emit individual objects.

## Important APIs/Data Structures
- C-only fallback sections implement `setlocale`, `localeconv`, `and nl_langinfo with fixed C/POSIX data when __UCLIBC_HAS_LOCALE__` is absent.
- Full locale state uses `struct __uclibc_locale_struct`, `__global_locale_data`, `__global_locale`, `and optional __curlocale_var`.
- `setlocale` delegates updates to `newlocale` and formats human-readable category strings with `update_hr_locale`.
- `localeconv` maps fields from the current locale to a static `struct lconv`.
- `_locale_init_l` initializes category offsets, ctype tables, codeset pointers, and C-locale defaults; `_locale_set_l` applies a locale selector to a locale object.
- Collation helpers parse packed collation data into `__collate_t` tables.
- `nl_langinfo` and xlocale variants return indexed category strings.
- `newlocale`, `duplocale`, `freelocale`, `uselocale`, `__curlocale`, `__curlocale_set`, `and __locale_mbrtowc_l` implement extended locale support.

## Control Flow
C-only builds take short fixed-data paths. Full-locale builds initialize a global locale object, translate locale names/environment variables into compact selector bytes, apply category changes through `_locale_set_l`, update ctype/collation/numeric derived fields, and expose the current locale through global or per-thread hooks. `newlocale` validates masks and locale strings, handles composite `LC_*=` specifications and environment fallbacks, allocates or updates locale objects, and calls `_locale_set_l`. `uselocale` swaps the current locale object, while duplication/freeing deep-copy or release collation tables. `__locale_mbrtowc_l` converts one multibyte character using UTF-8, 7-bit, or 8-bit locale tables.

## Dependencies
- Internal locale data from `<bits/uClibc_locale.h>` and generated mmap-like tables referenced through `__locale_mmap`.
- Standard headers `<locale.h>`, `<langinfo.h>`, `<nl_types.h>`, `<ctype.h>`, `<wchar.h>`, and allocation/string APIs.
- Wrapper selector files in this work item.
- Configuration symbols for locale, xlocale, wchar, UTF-8, 8-bit ctype locales, signed ctype, and threads.
- Environment variables `LC_ALL`, category-specific `LC_*`, and `LANG` in `newlocale` when locale string is empty.

## Integration Points
- Central implementation for all listed locale wrapper objects.
- Initialized from `__uClibc_init` through `_locale_init` when locale support exists.
- Feeds ctype, collation, numeric formatting, message/time names, `strcoll`/`strxfrm` support, and xlocale APIs.
- Provides hidden helpers used by other libc components needing current-locale or locale-specific multibyte conversion.

## Risks
- The implementation assumes generated locale table layouts and many fixed offsets; data-format drift can corrupt locale state.
- C-only and full-locale paths have very different behavior, so tests must cover both configurations.
- Static `localeconv` and C-only data are not reentrant by object identity even if contents are stable.
- Collation table allocation and deep-copy logic must avoid leaks and double frees.
- Environment parsing treats invalid locale environment values as errors for selected categories.
- 8-bit ctype table patching is complex and sensitive to signed-char configuration.
- Thread current-locale hooks are weak in this file and can be overridden by thread support.

## Test/Build Signals
- Build matrix should include C-only, `UCLIBC_HAS_LOCALE`, `UCLIBC_HAS_XLOCALE`, threads, wchar, UTF-8, and 8-bit locale configurations.
- API tests should cover `setlocale`, `category queries`, `composite locale strings`, `environment fallback`, `localeconv`, `nl_langinfo`, `nl_langinfo_l`, `newlocale`, `duplocale`, `freelocale`, `uselocale`, and current-locale hooks.
- Data tests should verify decimal/thousands separators, codeset names, ctype case maps, collation initialization, and `__locale_mbrtowc_l` for ASCII, UTF-8, and 8-bit inputs.
- Memory tests should check allocation failure paths and collation table ownership.
