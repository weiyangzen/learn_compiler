# Research: sources/sysprof/src/sysprof/sysprof-frame-utility.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-frame-utility.c`
Template-backed utility widget displaying details for a `SysprofDocumentFrame` within a `SysprofSession`. Important symbols are the `session` and `frame` properties and `format_time_offset()`, which formats nanosecond offsets into `HH:MM:SS.xxxx`. Dependencies are GTK templates, Sysprof session/document frame types, and Sysprof time constants. Risk: the time formatting math appears inconsistent, mixing seconds-scaled values with repeated division by `SYSPROF_NSEC_PER_SEC`, so subsecond formatting deserves scrutiny.
