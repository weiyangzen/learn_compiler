# Research: sources/lttng-tools/src/bin/lttng-relayd/cmd.hpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/cmd.hpp`
Purpose: umbrella include for all shown versioned relay command parsers. Symbols/config: includes `cmd-2-1`, `2-2`, `2-4`, `2-11`, `2-15`. Depends on those headers only. Integration role: simplifies parser dispatch inclusion elsewhere in relayd. Risks/study notes: header order can matter if shared declarations/macros collide, though none are visible here.
