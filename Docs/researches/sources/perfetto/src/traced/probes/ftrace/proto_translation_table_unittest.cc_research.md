# Research: sources/perfetto/src/traced/probes/ftrace/proto_translation_table_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/proto_translation_table_unittest.cc`
Purpose: broad behavioral coverage for translation-table construction, format inference, generic event generation, compact sched validation, function-graph special-casing, and event-filter logic. It tests against real tracefs snapshots and mocks.

Important coverage: confirms `ftrace/print` fallback decoding, field-strategy selection, header-page size handling for 32/64-bit variants, dynamic descriptor generation for generic events, and kprobe create/remove/recreate flows. Study notes: this is the main executable specification for `ProtoTranslationTable`; if researching edge cases, start here alongside `InferFtraceType` tests.
