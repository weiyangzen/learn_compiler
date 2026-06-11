# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-reader.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-reader.c`
- Purpose: core parser/iterator for Sysprof capture files, handling header validation, buffered positioned reads, endian conversion, typed frame decoding, file extraction, and reader copying.
- Key symbols/config: `SysprofCaptureReader` stores fd, aligned buffer, parse position, byte order, cached header/end-time/stat/file list; `sysprof_capture_reader_ensure_space_for()` keeps enough aligned bytes buffered; per-frame `read_*` functions validate type/length/null terminators and bswap fields as needed; helper APIs include `peek_*`, `skip`, `splice`, `save_as`, `list_files`, `find_file`, and JIT map iterator helpers.
- Dependencies/integration: depends on internal I/O helpers (`_sysprof_pread`, `_sysprof_sendfile`, `_sysprof_write`), frame type definitions, and writer APIs for splicing; this is the main deserialization layer used by cursors and other higher-level consumers.
- Risks/study notes: robustness relies on defensive length/alignment checks against malformed files, but some paths mutate buffered frame contents in place during byte-swapping; `list_files()` caches and duplicates names after scanning from the current reader position, so callers should understand/reset cursor state if they need full-file traversal again.
