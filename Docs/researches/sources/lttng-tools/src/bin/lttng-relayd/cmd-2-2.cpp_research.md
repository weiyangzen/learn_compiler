# Research: sources/lttng-tools/src/bin/lttng-relayd/cmd-2-2.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-2.cpp`
Purpose: parses relay protocol 2.2 add-stream payloads with tracefile rotation fields. Important symbols: `cmd_recv_stream_2_2()`. Depends on fixed-size protocol struct, endian conversion for `tracefile_size/count`, and string-length validation. Integration role: supports older clients with rotation metadata but fixed-layout names. Risks/study notes: like 2.1, returns heap-allocated strings and assumes callers manage them correctly.
