# Research: sources/sysprof/src/sysprof-live-unwinder/sysprof-live-process.h

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-process.h`
- Purpose: public local header for reference-counted live-process unwind objects.
- Important API: constructor/ref/unref, liveness query, map invalidation hook, `sysprof_live_process_unwind(...)`.
- Dependencies: GLib scalar types only in the header surface.
- Integration role: narrow abstraction boundary between the live-unwinder object and the DWARF/pidfd implementation.
- Risks: API exposes raw stack/register buffers and address arrays, so callers must respect architecture-specific contracts.
- Study notes: no GObject here; lifetime is manual via atomic refcount box helpers in the `.c` file.
