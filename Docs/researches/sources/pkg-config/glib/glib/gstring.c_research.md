# Research: sources/pkg-config/glib/glib/gstring.c

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gstring.c`
- Purpose: implementation of `GString`, GLib’s growable NUL-terminated byte/string buffer.
- Important symbols: growth helpers `nearest_power()` and `g_string_maybe_expand()`, lifecycle APIs (`g_string_new*`, `g_string_free`, `g_string_free_to_bytes`), mutation APIs (`append`, `prepend`, `insert`, `overwrite`, `erase`, `set_size`), and formatting/URI helpers.
- Dependencies: GLib allocation primitives, `GBytes`, UTF-8 helpers (`g_utf8_get_char_validated`, `g_utf8_skip`), ASCII case helpers, and `g_vasprintf()`.
- Integration role: shared mutable buffer type for text and binary-with-length use cases. `gspawn.c` uses `GString` to accumulate child stdout/stderr.
- Risks: `g_string_set_size()` leaves newly extended bytes uninitialized; `g_string_insert_unichar()` encodes by bit-width and does not visibly validate Unicode scalar range; growth is exponential and never shrinks automatically; public callers can hold raw `str` pointers that may become invalid after mutation.
- Study notes: implementation carefully handles self-insertion/overlap in `g_string_insert_len()`; invariants are `str[len] == '\0'` and `allocated_len > len`; `g_string_append_uri_escaped()` percent-encodes non-URI-safe bytes and optionally passes through validated UTF-8.
