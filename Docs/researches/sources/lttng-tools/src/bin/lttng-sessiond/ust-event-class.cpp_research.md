# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-event-class.cpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-class.cpp`
Purpose: UST-specific event-class constructor/destructor glue layered on top of the generic trace event-class model.

Important symbols/configuration: `ust::event_class` constructor forwards ID, stream-class ID, loglevel, name, model URI, and a payload `structure_type` to base `trace::event_class`, then stores UST session/channel object descriptors plus signature and initializes RCU hash/list nodes; `event_class_destroy()` is a simple `delete` helper intended for post-hash-removal RCU paths.

Dependencies/integration: depends on generic trace field/type classes and URCU node initialization. It is the representation used when app notify paths register events into a trace class.

Risks: destruction comments make clear that hash-table removal and RCU grace timing are external responsibilities; using `event_class_destroy()` too early would race readers.

Study notes: small file, but it explains how UST-specific runtime identifiers (`session_objd`, `channel_objd`, `signature`) are attached to otherwise generic event metadata.
