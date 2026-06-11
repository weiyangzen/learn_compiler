# Research: sources/pkg-config/glib/glib/gunicodeprivate.h

Source group: `group-007625-654901709c0c`
Grouped report: `Docs/researches/groups/group-007625-654901709c0c_research.md`

## `sources/pkg-config/glib/glib/gunicodeprivate.h`
- Purpose: internal declaration for wide-char normalization helper `_g_utf8_normalize_wc()`.
- Important symbols/config:
  - `_g_utf8_normalize_wc(const gchar *str, gssize max_len, GNormalizeMode mode)` returns a `gunichar*`.
  - Includes only `gtypes.h`, so it relies on surrounding GLib headers/macros already being available.
- Dependencies: private consumers need `GNormalizeMode` and `gunichar` definitions from the wider Unicode headers; `gunicollate.c` uses it when `wchar_t` collation is available.
- Integration role: bridges public UTF-8 normalization and internal UCS-4/wchar_t consumers. It lets code such as `g_utf8_collate()` avoid round-tripping through UTF-8 when feeding `wcscoll`/`wcsxfrm`.
- Risks:
  - Private header, so its signature is not a public ABI promise but is still cross-file coupling inside GLib.
  - No visible contract here about UTF-8 validation or ownership beyond raw pointer return; callers must know internal conventions.
- Study notes:
  - This is effectively the normalization engine entry point for internal code paths that want normalized code points instead of normalized UTF-8 bytes.
