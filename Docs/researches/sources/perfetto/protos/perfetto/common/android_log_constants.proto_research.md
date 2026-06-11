# Research: sources/perfetto/protos/perfetto/common/android_log_constants.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/android_log_constants.proto`
- Purpose: shared enums for Android log buffers and priorities.
- Important symbols: `AndroidLogId`, `AndroidLogPriority`.
- Integration role: imported by logging config/data protos so code and config share stable numeric values.
- Risks: enum numbers are protocol-stable and must match Android `android/log.h` expectations.
