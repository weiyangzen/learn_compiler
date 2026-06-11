# Research: sources/perfetto/protos/perfetto/trace/android/android_log.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/android_log.proto`
Purpose: Android logcat packet format with event logs and stats. Key symbols: `AndroidLogPacket.LogEvent`, `Arg` `oneof`, `Stats`; imports log constants enums. Dependencies: `protos/perfetto/common/android_log_constants.proto`. Integration role: carries log buffers into Perfetto while preserving event-log structured args and flush-time counters. Risks/study: `timestamp` uses CLOCK_REALTIME unlike much of Perfetto, so clock alignment matters; `args` only apply to `LID_EVENTS`.
