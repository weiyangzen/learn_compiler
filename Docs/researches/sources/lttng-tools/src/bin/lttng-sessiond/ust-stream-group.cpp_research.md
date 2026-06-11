# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-group.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-stream-group.cpp`
- Purpose: implements a thin runtime holder for one UST stream group/channel object plus its related schema/config references.
- Important symbols: constructor stores `consumer_key`, `channel_object`, config, `trace_class`, and `stream_class`; accessors expose duplication and a `_sent_to_consumer` lifecycle bit.
- Dependencies/integration: extends generic `stream_group<ust_object_data>` and is used to tie consumer objects to trace metadata generation state.
- Risks/study notes: state is mostly passive; correctness depends on referenced `trace_class`/`stream_class` outliving the stream group.
