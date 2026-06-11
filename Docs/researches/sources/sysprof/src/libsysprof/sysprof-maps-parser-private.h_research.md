# Research: sources/sysprof/src/libsysprof/sysprof-maps-parser-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-maps-parser-private.h`
- Purpose: private parser interface for `/proc/<pid>/maps`-style text.
- Key symbols: `SysprofMapsParser` wraps `LineReader`; init and `next()` return begin/end addresses, file offset, inode, and filename.
- Dependencies/integration: used by the Linux instrument when turning process maps into capture map frames.
- Risks/study notes: filename is heap-allocated output; parser is line-oriented, not stream-oriented.
