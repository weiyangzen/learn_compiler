# Research: sources/sysprof/src/libsysprof/sysprof-document-counter.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-counter.c`
Implements `SysprofDocumentCounter` as both metadata container and `GListModel` of `SysprofDocumentCounterValue` objects; it exposes typed random access and computes sorted min/max ranges. Study points: `_sysprof_document_counter_new()` takes ownership of the passed `GRefString`s/`GArray` without ref’ing them, and `_calculate_range()` sorts values in place and sanitizes oversized doubles by mutating them to `0`, which changes the underlying sample data.
