# Research: sources/lttng-tools/src/bin/lttng-relayd/cmd-2-1.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-1.cpp`
Purpose: parses relay protocol 2.1 add-stream payloads. Important symbols: `cmd_recv_stream_2_1()`, local `lttcomm_relayd_add_stream`. Depends on `lttng_buffer_view`, relay protocol struct definitions, and bounded `lttng_strnlen`. Integration role: decodes path/channel names from older relay clients. Risks/study notes: validates NUL termination and length but still allocates raw `char *` results that callers must free.
