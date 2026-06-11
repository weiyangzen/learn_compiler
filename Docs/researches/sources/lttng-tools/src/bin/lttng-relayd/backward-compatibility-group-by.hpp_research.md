# Research: sources/lttng-tools/src/bin/lttng-relayd/backward-compatibility-group-by.hpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/backward-compatibility-group-by.hpp`
Purpose: declares the backward-compatibility path rewrite helper. Symbols/config: `backward_compat_group_by_session()`. Depends only on `time_t`. Integration role: public declaration for relayd path/grouping code. Risks/study notes: returned string is heap-allocated and caller-owned.
