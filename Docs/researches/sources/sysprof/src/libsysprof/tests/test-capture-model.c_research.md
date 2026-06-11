# Research: sources/sysprof/src/libsysprof/tests/test-capture-model.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-capture-model.c`
- Exhaustive capture-frame dumper that loads a document with `sysprof_no_symbolizer_get()` and prints frame-specific fields for many document types.
- Important integration coverage: logs, marks, processes, metadata, file chunks, fork, overlays, mmaps, jitmaps, D-Bus messages, counter defs/sets, allocations, and generic traceable stack depth.
- Study note: strong source of “what data shapes exist in the capture model” without invoking symbol resolution.
