# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-writer.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-writer.c`
- Purpose: core capture-file writer: buffer management, frame serialization, jitmap deduplication, stats, file save/splice, and reader creation.
- Important symbols/configuration: `_SysprofCaptureWriter` structure, `DEFAULT_BUFFER_SIZE`, `MAX_COUNTERS`, `MAX_UNWIND_DEPTH`, frame emitters (`add_map`, `add_mark`, `add_sample`, `add_allocation`, etc.), jitmap cache/flush logic, `_sysprof_capture_writer_add_raw()`, `_sysprof_capture_writer_set_time_range()`.
- Dependencies/integration: writes structs from `sysprof-capture-types.h`, uses util-private I/O shims, exposes public API through `sysprof-capture-writer.h`, and interoperates with reader creation/splicing.
- Risks/study notes: `sysprof_capture_writer_add_trace()` initializes frames with `SYSPROF_CAPTURE_FRAME_SAMPLE` instead of `SYSPROF_CAPTURE_FRAME_TRACE`; that looks like a real serialization bug. `sysprof_capture_writer_add_dbus_message()` does not increment `stat.frame_count`, unlike most other emitters. Jitmap flushing writes directly to `fd` rather than the main buffer, so ordering assumptions matter.
