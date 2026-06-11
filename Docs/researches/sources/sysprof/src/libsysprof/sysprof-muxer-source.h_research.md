# Research: sources/sysprof/src/libsysprof/sysprof-muxer-source.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-muxer-source.h`
Purpose: tiny factory header for the muxer source. Important symbols: `sysprof_muxer_source_new(capture_fd, writer)`. Dependencies: GLib `GSource` and `sysprof-capture.h`. Integration: exposes the source to code that wants to attach capture-FD ingestion to a main context. Study note: no public type is exported; this is just a source constructor.
