# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-group.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-group.hpp`
- Purpose: declares the UST stream-group runtime model and documents its per-UID vs per-PID semantics.
- Important symbols: `duplicate_channel_object()`, `mark_sent_to_consumer()`, config/trace/stream accessors.
- Dependencies/integration: uses `ust_object_data` as the channel object transport wrapper and inherits stream-instance management from the generic base.
- Risks/study notes: comments are the key value here, explaining that per-PID groups may not centrally own stream objects even though they still track consumer/channel identity.
