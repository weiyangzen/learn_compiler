# Research: sources/pkg-config/glib/glib/gconvert.c

Source group: `group-007612-8c76a73ba55d`
Grouped report: `Docs/researches/groups/group-007612-8c76a73ba55d_research.md`

## `sources/pkg-config/glib/glib/gconvert.c`
- Purpose: implements charset conversion, locale/file-name conversion, and `file:` URI escaping/unescaping on top of `iconv` or a Windows fallback.
- Important symbols: `G_DEFINE_QUARK (g_convert_error, g_convert_error)` defines the error domain; `g_iconv_open/g_iconv/g_iconv_close` wrap raw converters; `g_convert*`, `g_locale_*`, `g_filename_*`, `g_uri_list_extract_uris()` provide higher-level APIs.
- Conversion flow: `open_converter()` normalizes errors; `g_convert_with_iconv()` manages dynamic output growth, reset-flush of iconv state, and UTF-8/locale error conversion; `g_convert_with_fallback()` retries via UTF-8 and substitutes either a caller fallback or `\u`/`\U` escapes.
- Filename handling: Unix uses per-thread `GFilenameCharsetCache` plus `G_FILENAME_ENCODING` / `G_BROKEN_FILENAMES`; Windows pretends GLib filename API is UTF-8 and adds 32-bit compatibility wrappers.
- URI handling: `g_escape_uri_string()`, `g_unescape_uri_string()`, `hostname_validate()`, `g_filename_to_uri()`, and `g_filename_from_uri()` implement `file:` URI round-tripping with platform-specific Windows drive handling.
- Dependencies: native `iconv` or bundled `win_iconv.c`, locale/charset helpers, UTF-8 utilities, path helpers, `GSList`, thread-local storage, and GLib error APIs.
- Risks: `g_convert*` is explicitly not suitable for streaming stateful encodings across multiple calls; filename charset cache refresh is keyed to locale charset and may not notice late `G_FILENAME_ENCODING` env changes alone; URI parsing is deliberately pragmatic rather than a full RFC validator.
- Study notes: this file mixes three concerns that often interact in GLib codebases: raw encoding conversion, platform filename policy, and human-display fallback behavior.
