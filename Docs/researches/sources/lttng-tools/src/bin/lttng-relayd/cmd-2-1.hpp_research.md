# Research: sources/lttng-tools/src/bin/lttng-relayd/cmd-2-1.hpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-1.hpp`
Purpose: declaration of the protocol 2.1 stream parser. Symbols/config: `cmd_recv_stream_2_1()`. Depends on relayd types and buffer-view API. Integration role: included via `cmd.hpp` for version-dispatched parsing. Risks/study notes: API ownership semantics are implicit in comments rather than types.
