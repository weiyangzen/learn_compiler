# Research: sources/lttng-tools/src/bin/lttng-relayd/backward-compatibility-group-by.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/backward-compatibility-group-by.cpp`
Purpose: reconstructs a “group output by session” path for older producers. Important symbols: `DATETIME_REGEX` and `backward_compat_group_by_session()`. Depends on `regex.h`, `time_to_datetime_str()`, session name/hostname invariants, and path tokenization with `strtok_r`. Integration role: compatibility layer for producer versions `>= 2.4` and `< 2.11` when deriving relay output paths. Risks/study notes: logic is heuristic because old protocol paths are ambiguous; path parsing assumes `/` is absent from session names and hostnames, and false-positive datetime matches are explicitly discussed.
