# Research: sources/pkg-config/glib/glib/gmarkup.c

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmarkup.c`
- Implements GLib’s incremental “simple XML subset” parser and writer helpers. Core state lives in `GMarkupParseContext`, with a byte-oriented state machine `GMarkupParseState` covering tag open/close, attributes, text, passthrough sections, and terminal `STATE_ERROR`.
- Important symbols: `g_markup_parse_context_new/ref/unref/free`, `g_markup_parse_context_parse/end_parse`, subparser support via `g_markup_parse_context_push/pop`, escaping via `g_markup_escape_text`, formatted escaping via `g_markup_{v,}printf_escaped`, and attribute decoding via `g_markup_collect_attributes`.
- Dependencies are mostly core GLib utilities: `GString`, `GSList`, atomics, slice allocation, UTF-8 helpers, localized error formatting, and test/debug macros like `g_return_*`. It relies on caller-supplied `GMarkupParser` callbacks for semantic handling.
- Integration role: this is the engine behind the public `gmarkup.h` API. It parses incrementally across arbitrary chunk boundaries, caches partial tokens in `partial_chunk`, tracks currently open tags in `tag_stack`, and normalizes/decodes entities before dispatching to `start_element`, `text`, `passthrough`, and `end_element`.
- Risks: parser correctness depends on many fine-grained transitions; malformed callback behavior can leak subparser user data unless `g_markup_parse_context_pop()` is paired correctly. `set_error()` computes `s_valid` but passes `s` to `set_error_literal()`, so the apparent “make error UTF-8 safe” intent is not actually used in the visible code.
- Study notes: the hot path optimizes ASCII names with `name_validate()` and falls back to UTF-8-aware `slow_name_validate()`. `unescape_gstring_inplace()` is central: it rewrites text/attribute buffers in place, normalizes XML newlines, handles numeric and named entities, and distinguishes attribute-value normalization from element text.
