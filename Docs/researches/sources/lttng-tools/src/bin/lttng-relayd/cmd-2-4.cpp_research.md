# Research: sources/lttng-tools/src/bin/lttng-relayd/cmd-2-4.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-4.cpp`
Purpose: parses relay protocol 2.4 create-session payloads. Important symbols: `cmd_create_session_2_4()`. Depends on fixed-layout `lttcomm_relayd_create_session_2_4`, bounded string checks, and endian conversion. Integration role: old-session parser before variable-length 2.11 payloads. Risks/study notes: `snapshot` is read as a 32-bit integer and assigned to `bool`, so protocol encoding assumptions matter.
