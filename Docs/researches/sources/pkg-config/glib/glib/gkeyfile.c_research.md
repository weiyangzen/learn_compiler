# Research: sources/pkg-config/glib/glib/gkeyfile.c

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/gkeyfile.c`
- Purpose: Full implementation of `GKeyFile`, GLib’s UTF-8 `.ini`/desktop-entry style parser, serializer, mutation API, typed getters/setters, locale handling, and comment preservation.
- Important symbols: `GKeyFile` owns ordered `groups`, `group_hash`, `parse_buffer`, `list_separator`, parsing `flags`, locale cache, and atomic `ref_count`. `GKeyFileGroup` stores a group name, optional top comment, ordered `key_value_pairs`, and `lookup_map`. `GKeyFileKeyValuePair` uses `key == NULL` for comments.
- Dependencies/config: Uses GLib containers (`GList`, `GHashTable`, `GString`, `GSList`), file helpers (`g_open`, `g_get_*_data_dirs`), UTF-8 utilities, translated errors, and platform `read/fstat/stat`.
- Integration role: `load_from_file/data/dirs/data_dirs` feed the incremental parser; serialization preserves ordering by storing new groups/keys at list heads and iterating from list tail. `KEEP_COMMENTS` and `KEEP_TRANSLATIONS` influence parse retention; typed APIs build on raw `get_value/set_value`.
- Risks:
  - Duplicate groups are merged and duplicate keys are last-write-wins by hash replacement; this intentionally differs from stricter specs.
  - `g_key_file_get_locale_string_list()` uses `g_strsplit()` on an already-unescaped string, so embedded escaped separators cannot round-trip correctly.
  - `g_key_file_get_int64()`/`get_uint64()` ignore `ERANGE` and return early on parse failure without freeing `s`, so overflow detection and cleanup are weak.
  - Parsing state is mutable and not thread-safe; `g_key_file_clear()`/re-init happens during each load.
- Study notes: The parser is line-buffered (`parse_buffer`) and tolerates CRLF by trimming `\r` before newline flush. Comments and blank lines are represented as comment pairs when comments are kept. Escaping rules are centralized in `g_key_file_parse_value_as_string()` and `g_key_file_parse_string_as_value()`. Locale filtering drops untranslated variants unless `KEEP_TRANSLATIONS` is set.
