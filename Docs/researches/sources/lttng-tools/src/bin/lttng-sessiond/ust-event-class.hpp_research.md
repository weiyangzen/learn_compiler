# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-event-class.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-class.hpp`
- Purpose: declares `lttng::sessiond::ust::event_class`, the UST-side specialization of `trace::event_class`, representing an event definition registered by a tracer and indexed inside the session daemon.
- Important symbols: constructor captures event `id`, `stream_class_id`, UST object descriptors (`session_objd`, `channel_objd`), `name`, `signature`, payload `fields`, `loglevel_value`, and optional `model_emf_uri`; `_metadata_dumped` tracks whether metadata was already emitted; `_node`/`_head` embed LFHT + RCU hooks.
- Dependencies/integration: inherits from generic trace schema classes via `event-class.hpp`/`field.hpp`; participates in `ust-stream-class` hash tables and RCU destruction; `fmt::formatter` serializes identity fields for diagnostics.
- Risks/study notes: object lifetime is intentionally non-copyable/non-movable because hash-table/RCU embedding makes relocation unsafe; matching comments mention `<event_name/signature>`, but actual comparison logic lives elsewhere and should be studied with `ust-stream-class.cpp`.
