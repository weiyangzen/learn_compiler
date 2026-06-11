# Research: sources/lttng-tools/include/lttng/log-level-rule-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/log-level-rule-internal.hpp`
Internal representation of log-level rules used by event rules. A single backing struct stores `type` and `level` for both “exactly” and “at least as severe as” variants, plus a compact comm struct and helpers for payload serialization, equality, copying, hashing, MI output, and conversion to legacy `lttng_loglevel_type`/value pairs. It depends on payload/buffer infrastructure and public event/log-level headers. Study note: this is a classic internal normalization layer simplifying daemon/protocol handling of two public rule shapes.
