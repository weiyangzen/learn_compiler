# Research: sources/pkg-config/glib/glib/gutf8.c

Source group: `group-007626-c5d6a96fc4d1`
Grouped report: `Docs/researches/groups/group-007626-c5d6a96fc4d1_research.md`

## `sources/pkg-config/glib/glib/gutf8.c`
- Purpose: low-level UTF-8/Unicode encoding, validation, traversal, reversal, and conversion routines among UTF-8, UCS-4, and UTF-16.
- Important symbols/configuration: core macros `UTF8_COMPUTE`, `UTF8_GET`, `UTF8_LENGTH`, `UNICODE_VALID`; global `g_utf8_skip` byte-length table; validated decoder split between `g_utf8_get_char_extended()` and `g_utf8_get_char_validated()`; fast validators `fast_validate()`/`fast_validate_len()`.
- Dependencies: GLib conversion/error APIs (`GError`, `G_CONVERT_ERROR_*`, `g_set_error_literal`), allocation/string helpers, gettext for translated error strings, and platform-specific headers for charset/Windows support.
- Integration role: foundational text-processing layer used by higher Unicode-property code (`guniprop.c`) and by path, locale, file, and Windows interop code elsewhere in GLib.
- Risks: legacy 5- and 6-byte UTF-8 handling remains in encode/decode helpers even though Unicode-valid code points top out at 4 bytes; some APIs assume valid UTF-8 (`g_utf8_get_char`, `g_utf8_strncpy`, `g_utf8_strreverse`) and document undefined or unsafe behavior otherwise; `_g_utf8_make_valid()` repairs invalid bytes one byte at a time with U+FFFD, which is pragmatic but lossy.
- Study notes: separate “unsafe fast path” APIs from validated APIs; conversions generally do a first pass for size/counting and a second pass for materialization; `g_utf8_offset_to_pointer()` negative-offset logic uses the “stutter stepping” optimization called out in comments.
