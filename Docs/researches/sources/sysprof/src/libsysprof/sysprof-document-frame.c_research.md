# Research: sources/sysprof/src/libsysprof/sysprof-document-frame.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-frame.c`
Implements the common frame base class and the factory that maps raw `SysprofCaptureFrame.type` values to concrete subclasses like sample, mmap, log, mark, process, ctrdef/ctrset, and D-Bus message. Two visible risks stand out: `_sysprof_document_frame_new()` accepts `end_time` but does not use it, and `sysprof_document_frame_dup_time_string()` appears to scale nanoseconds incorrectly by dividing to seconds too early and then dividing by `SYSPROF_NSEC_PER_SEC` again.
