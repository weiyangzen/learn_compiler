# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-class.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-class.hpp`
- Purpose: declares immutable trace metadata event-class objects.
- Important symbols: `id`, `stream_class_id`, `log_level`, `name`, optional `model_emf_uri`, and optional payload type tree; `accept()` supports visitor-based serialization/export.
- Dependencies: `field.hpp`, UUID/optional/string support.
- Integration role: one node in the in-memory trace schema graph shared with stream/trace/field classes.
- Risks: copy/move disabled, so ownership is strictly heap/object graph based.
- Study notes: payload is owned as `type::cuptr`, matching the rest of the trace type system.
