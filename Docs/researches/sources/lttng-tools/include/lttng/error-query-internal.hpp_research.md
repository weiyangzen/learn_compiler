# Research: sources/lttng-tools/include/lttng/error-query-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/error-query-internal.hpp`
Purpose: internal model and serialization hooks for error queries and result sets. Important symbols: target-type enum (`TRIGGER/CONDITION/ACTION`), borrow helpers to access query targets, serialize/deserialize routines for queries/results/result-collections, result construction (`counter_create`), MI serialization. Dependencies: payload/payload-view, full `lttng.h`, trigger/action types, MI writer. Integration role: underpins command-endpoint diagnostics by turning trigger/action state into structured query payloads and returned counters. Risks/study notes: the condition/action borrow helpers return trigger-derived objects, so target identity is indirect; serialization and MI formats are separate surfaces that must stay aligned.
