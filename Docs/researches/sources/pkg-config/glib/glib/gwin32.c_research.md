# Research: sources/pkg-config/glib/glib/gwin32.c

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gwin32.c`
Purpose: Win32-specific utility implementation for locale names, error messages, installation-directory discovery, Windows version querying, filename conversion, and one POSIX-compatibility shim.

- Important symbols: `g_win32_ftruncate()`, `g_win32_getlocale()`, `g_win32_error_message()`, `g_win32_get_package_installation_directory_of_module()`, deprecated `g_win32_get_package_installation_directory[_utf8]()` and `_subdirectory[_utf8]()`, `g_win32_get_windows_version()`, `g_win32_locale_filename_from_utf8()`.
- Dependencies: heavy Windows API usage (`GetThreadLocale`, `GetLocaleInfo`, `FormatMessageW`, `GetModuleFileNameW`, `GetModuleHandleW`, `GetVersion`, `GetShortPathNameW`), plus GLib conversion/string helpers and `gthreadprivate.h` for one-time init/locking utilities.
- Locale handling: `g_win32_getlocale()` prefers `LC_ALL`/`LC_MESSAGES`/`LANG` overrides, otherwise maps Windows locale components to Unix-style `lang_COUNTRY[@Script]`, with explicit Azeri/Serbian/Uzbek script special cases.
- Installation-path logic: `get_package_directory_from_module()` caches discovered module roots in a static `GHashTable`; module directories are normalized to parent if the leaf is `bin` or `lib`.
- ABI compatibility: on non-`_WIN64`, legacy functions convert between system codepage and UTF-8 to preserve older DLL ABI expectations.
- Risks: file comments admit Win32 code is not fully MT-safe; caching table lifetime is process-global with no teardown; deprecated package-parameter behavior is ignored except for warning emission; `MAX_PATH`-bounded buffers may truncate unusual paths.
- Study notes: this file mixes modern UTF-16-based Windows handling with older codepage-compatibility shims, which is why there are paired UTF-8 and non-UTF-8 entry points.
