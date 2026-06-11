# Research: sources/perfetto/src/traced/probes/android_log/android_log_data_source.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_log/android_log_data_source.cc`
- Purpose: streams Android logd records from `/dev/socket/logdr`, parses both textual and binary event buffers, filters them, and emits `AndroidLogPacket` trace data plus flush-time stats.
- Important symbols/config: `logger_entry_v4` ABI struct, `mode_` command string construction (`stream ... lids=...` with optional `tail=1`), `ParseTextEvent`, `ParseBinaryEvent`, `/system/etc/event-log-tags` parsing, tag/prio filters, delayed batch reads on the task runner.
- Risk/study notes: parser is tightly coupled to Android log wire format; binary event parsing intentionally only supports top-level lists and known tag definitions, so unknown/malformed events are dropped and counted in stats.
