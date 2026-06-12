# Research: sources/uclibc-ng/utils/poparser.c

## Purpose
Provides a small streaming parser for gettext PO files, decoding string fragments and invoking a callback for completed `msgctxt`, `msgid`, `msgid_plural`, and `msgstr` entries.

## Important APIs/Data Structures
- Public functions: `poparser_init`, `poparser_feed_line`, `poparser_finish`.
- `get_type_and_start()` classifies lines and locates quoted string content.
- `get_length_and_convert()` strips quotes, optionally converts declared charset to UTF-8 with iconv, and unescapes C-style sequences.
- `action_tbl` in `poparser_feed_line()` defines valid transitions between PO entry types.
- Global `fuzzymark` skips fuzzy entries.

## Control Flow
`poparser_init()` resets parser state and defaults `nplurals` to 2. Each `poparser_feed_line()` classifies the line, skips fuzzy-marked records, either appends string data, processes the previous completed entry through the callback, ignores comments/invalid lines, or aborts on invalid transitions. `poparser_finish()` feeds an empty line to flush the last entry.

## Dependencies
Depends on `poparser.h`, `StringEscape.h` for `unescape`, `iconv` for charset conversion, ctype/assert/stdlib/string.

## Integration Points
Used by `msgfmt.c` and `msgmerge.c` to avoid duplicating PO parsing. Callback consumers inspect `struct po_info` and copy `info->text` before the work buffer is reused.

## Risks
Malformed input commonly triggers `abort()` instead of returning parse errors. `fuzzymark` is global, so concurrent parsers interfere. Charset length is asserted to fit a 12-byte field. The iconv descriptor opened in `get_length_and_convert()` is not closed and is opened twice in the success path. Buffer overflow protection depends on `unescape()` truncation behavior.

## Test/Build Signals
Tests should feed multiline strings, comments, fuzzy entries, headers with charset/nplurals, contexts, plurals, indexed msgstr forms, invalid transitions, non-UTF-8 charset conversion, and final flush behavior.
