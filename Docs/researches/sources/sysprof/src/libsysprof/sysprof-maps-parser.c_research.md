# Research: sources/sysprof/src/libsysprof/sysprof-maps-parser.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-maps-parser.c`
- Purpose: regex-based implementation of `/proc/maps` parsing.
- Key symbols/configuration: lazily initialized `address_range_regex`; `sysprof_maps_parser_next()` extracts captures for range, offset, inode, and path, strips `" (deleted)"`, zeroes inode/offset for `"[vdso]"`, and returns one mapping at a time.
- Dependencies/integration: uses `LineReader` and GLib regex/match APIs; feeds `sysprof_capture_writer_add_map()`.
- Risks/study notes: parser only accepts mappings matching the exact regex shape, so unusual kernel formatting will be skipped; lazy global regex initialization is unsynchronized; the deleted-file suffix trimming uses pointer arithmetic that assumes the suffix is present when the `memcmp()` branch runs.
