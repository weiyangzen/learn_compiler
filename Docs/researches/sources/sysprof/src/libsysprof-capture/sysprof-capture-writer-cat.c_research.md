# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-writer-cat.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-writer-cat.c`
- Purpose: merges a `SysprofCaptureReader` stream into a destination `SysprofCaptureWriter`, translating IDs that are local to the source capture.
- Important symbols/configuration: `TranslateTable` for address/counter remapping, two-pass processing for `SYSPROF_CAPTURE_FRAME_JITMAP`, then per-frame rewrite logic for maps, marks, samples, traces, counter definitions/sets, files, allocations, overlays, DBus messages, etc.
- Dependencies/integration: depends heavily on the reader typed APIs and the writer add/define/set methods. It finalizes the destination header time range via `_sysprof_capture_writer_set_time_range()`.
- Risks/study notes: stack VLAs `SysprofCaptureAddress addrs[frame->n_addrs]` are driven by capture input and could blow the stack on malformed/hostile data. The `CTRDEF` and `CTRSET` paths allocate temporary arrays with `calloc`/`_sysprof_reallocarray` but never free them in the visible code, so the concatenation path leaks memory. Unknown frame types are silently skipped rather than raw-copied.
