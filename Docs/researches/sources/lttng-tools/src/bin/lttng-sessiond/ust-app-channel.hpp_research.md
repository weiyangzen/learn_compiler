# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-channel.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-channel.hpp`
Declares `app_channel` and `app_stream`, including mutable state for UST object handles, consumer keys, expected streams, contexts/events maps, and objd-registry tokens. Integration role: primary per-application channel/session model used by UST orchestration. Study note: maps are keyed by stable configuration pointers rather than copied configs, so lifetime assumptions about session configuration are fundamental.
