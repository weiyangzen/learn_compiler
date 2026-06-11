# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libzzz.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libzzz.h`
Purpose: declaration header for `zzz()`. Unlike `foo`/`bar`, it does not use `LTTNG_EXPORT`.
Study notes: that difference may reflect local-only linkage expectations in the test setup. Risk is small, but export visibility changes could alter loader behavior across platforms.
