# Research: sources/sysprof/contrib/linereader/line-reader-private.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/contrib/linereader/line-reader-private.h`
- Purpose: tiny inline line-splitting helper over an in-memory mutable buffer.
- Key symbols/config: `LineReader` tracks `contents`, `length`, `pos`; `line_reader_init()` accepts `length < 0` to mean `strlen()`; `line_reader_next()` returns pointers into the original buffer and strips `\r` in CRLF.
- Dependencies/integration: header-only, GLib assertions, C string routines; intended for private internal parsing paths.
- Risks/study notes: no copying occurs, so caller must preserve buffer lifetime; typo in comment (“Ingore”) is harmless; last line without trailing newline is supported.
