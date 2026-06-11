# Research: sources/lttng-tools/include/lttng/event-field-value.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-field-value.h`
Purpose: public read-only API for inspecting captured event field values. Important symbols: field-value type/status enums; getters for scalar values, strings, arrays, and BLOB metadata/data. Dependencies: export layer and standard integer types. Integration role: consumer-side interface for notification/evaluation payloads, especially capture arrays returned by event-rule-match triggers. Risks/study notes: arrays can report `UNAVAILABLE` for individual elements, so consumers must not assume dense data; enum-specific label access is intentionally absent from the public API in this header subset.
