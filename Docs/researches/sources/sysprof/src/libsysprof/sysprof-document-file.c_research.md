# Research: sources/sysprof/src/libsysprof/sysprof-document-file.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-file.c`
Aggregates multiple `SysprofDocumentFileChunk` objects into a logical file and offers both eager `GBytes` extraction and streaming reads, with optional transparent gzip decompression. Risks: `_sysprof_document_file_new()` steals the `GPtrArray`; gzip error handling is effectively ignored in `dup_bytes()` and followed by assertions, so malformed compressed content may fail hard rather than cleanly.
