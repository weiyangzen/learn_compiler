# Research: sources/lttng-tools/src/bin/lttng-relayd/cmd-2-4.hpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/cmd-2-4.hpp`
Purpose: declaration of the protocol 2.4 session parser. Symbols/config: `cmd_create_session_2_4()`. Depends on relayd and buffer-view headers. Integration role: one branch in relayd’s backward protocol compatibility matrix. Risks/study notes: fixed-size payload ABI means struct packing/layout must match sender side.
