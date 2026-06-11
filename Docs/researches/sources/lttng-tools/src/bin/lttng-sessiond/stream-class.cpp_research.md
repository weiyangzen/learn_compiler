# Research: sources/lttng-tools/src/bin/lttng-sessiond/stream-class.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/stream-class.cpp`
Small implementation of the trace metadata `stream_class` base: constructor stores ID/header type/default clock, `accept()` performs visitor dispatch then recurses to event classes, and getters expose optional packet/event context/header types. Integration role: common polymorphic layer for TSDL generation and trace-class traversal. Study note: actual event-class traversal lives in derived `_accept_on_event_classes()` implementations not shown here.
