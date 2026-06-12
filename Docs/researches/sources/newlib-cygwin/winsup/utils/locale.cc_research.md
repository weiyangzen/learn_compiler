# Research: sources/newlib-cygwin/winsup/utils/locale.cc

## Purpose

`locale.cc` implements Cygwin's `locale` utility. It prints current locale environment/category state, lists available locales and charmaps, prints specific locale category keywords, and reports Windows-derived default locale names for input, user UI, system UI, regional format, and non-Unicode program settings.

## Important APIs and Data Structures

`loc_t` stores generated locale-list entries: POSIX name, language, territory, codeset, and whether the entry came from `locale.alias`. The global dynamic array `locale` is sorted with `compare_locales`.

Locale keyword data is organized in `lc_names_t` arrays for `LC_CTYPE`, `LC_NUMERIC`, `LC_TIME`, `LC_COLLATE`, `LC_MONETARY`, and `LC_MESSAGES`. Each entry names a keyword, identifies its value type, and stores one or two `nl_langinfo` keys. `cat_t categories[]` maps category names to `LC_*` constants and keyword arrays.

## Control Flow

`main` sets the process locale, parses options, and chooses one mode: list all locales, list charmaps, print a Windows-derived locale name, print requested category/keyword names, or print the current locale environment summary.

`print_all_locales` reads `/proc/locales`, converts Windows locale names into English language/country labels, adds entries with `add_locale`, sorts them, augments them with aliases from `/usr/share/locale/locale.alias`, sorts again, and prints each entry. Verbose mode prints archive/source and language metadata. `print_charmaps` streams `/proc/codesets`.

For keyword output, `print_names` resolves either a whole category or a single keyword. `print_lc` dispatches by type and uses helpers to format strings, semicolon-separated strings, multivalue strings, grouping bytes, integers, wide characters, and synthetic ctype names.

## Dependencies

The file depends on Cygwin `/proc/locales` and `/proc/codesets`, `locale.alias`, POSIX locale APIs (`setlocale`, `newlocale`, `nl_langinfo`, `nl_langinfo_l`), Cygwin path conversion for verbose archive display, and Windows locale APIs such as `GetLocaleInfoW`, `GetLocaleInfoEx`, `GetKeyboardLayout`, `GetUserDefaultLocaleName`, and `GetSystemDefaultLocaleName`.

## Integration Points

This utility bridges Windows locale identifiers to POSIX locale names and codesets. Its category and keyword names are script-facing and must align with `locale(1)` expectations and Cygwin's `nl_langinfo` extensions. The `/proc` files provide the authoritative supported locale and codeset lists.

## Risks

`add_locale` ignores its `codeset` parameter and instead derives codeset by constructing a locale with `newlocale`, so failures there would affect listing behavior. Alias parsing strips codeset suffixes from replacement names before lookup, which is intentional but sensitive to alias-file format. Several locale keyword values are accessed as raw bytes or `wchar_t *` from `nl_langinfo`, so type assumptions must match Cygwin's implementation. Output for Windows-derived locale names omits a trailing newline in the current code path.

## Test and Build Signals

Build validation requires Cygwin locale extensions and Windows locale APIs. Runtime tests should cover default `locale` output, `-a`, `-av`, `-m`, category output, keyword output with `-k`, Windows-derived modes `-i/-u/-s/-f/-n`, `-U`, missing or old `/proc/locales` handling, and alias entries.
