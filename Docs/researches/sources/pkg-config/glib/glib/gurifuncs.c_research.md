# Research: sources/pkg-config/glib/glib/gurifuncs.c

Source group: `group-007626-c5d6a96fc4d1`
Grouped report: `Docs/researches/groups/group-007626-c5d6a96fc4d1_research.md`

## `sources/pkg-config/glib/glib/gurifuncs.c`
- Purpose: small RFC 3986-oriented URI helper implementation for scheme parsing plus percent-escape/unescape operations.
- Important symbols/configuration: `unescape_character()` decodes two hex digits; `g_uri_unescape_segment()` is the main worker with optional end pointer and illegal-character filtering; `g_uri_parse_scheme()` validates `ALPHA *( ALPHA / DIGIT / "+" / "-" / "." )` before `:`; `g_uri_escape_string()` delegates to `g_string_append_uri_escaped()`.
- Dependencies: GLib ASCII helpers (`g_ascii_xdigit_value`, `g_ascii_isalpha`, `g_ascii_isalnum`), allocation/string APIs (`g_malloc`, `g_strndup`, `GString`), and C `strchr`/`strlen`.
- Integration role: convenience API for higher-level URI/file/network code that needs component-safe escaping and validation without pulling in a full parser.
- Risks: unescape rejects escaped NUL and optionally caller-specified bytes, so behavior depends on correct `illegal_characters` choice; it does not validate full URI structure beyond scheme parsing; duplicate `#include "config.h"` is harmless but noisy.
- Study notes: `g_uri_unescape_string()` is just a wrapper; the real semantics live in segment unescaping and scheme parsing. Good file for understanding GLib’s “small focused utility” style.
