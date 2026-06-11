# Research: sources/lttng-tools/src/common/session.xsd

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/session.xsd`
XML schema for persisted/exported session configuration, versioned `2.12`. It models sessions, domains, channels, events, contexts, outputs, snapshot outputs, rotation schedules, and process-attribute trackers, with many comments explicitly mapping XML values to internal enums/structs such as `lttng_channel_allocation_policy`, `lttng_event_type`, `lttng_domain`, and `struct lttng_channel`.
Important configuration constraints are embedded here: `name_type` max length `255`, unsigned integer bounds, `blocking_timeout_type` range `[-1, 2147483648000]`, fixed enum strings for domain/event/output/trace-format values, and compatibility support for both new `process_attr_trackers` and legacy `trackers`.
Integration role is ABI/schema compatibility between tools and saved session documents. Risks: schema and in-memory enum drift, duplicated “legacy” paths increasing parser complexity, and many optional/defaulted fields that can change semantics if defaults diverge from code.
