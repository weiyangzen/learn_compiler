# Research: sources/lttng-tools/src/common/event-rule/user-tracepoint.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/event-rule/user-tracepoint.cpp`
Provides the `LTTNG_EVENT_RULE_TYPE_USER_TRACEPOINT` implementation, extending the tracepoint pattern/filter/log-level model with an exclusion list stored in a dynamic pointer array. Core symbols are exclusion management (`add_name_pattern_exclusion`, count/get-at-index), payload serialization including exclusion lengths and strings, exclusion materialization into `struct lttng_event_exclusion`, and `generate_lttng_event()` which maps the log-level rule into `lttng_event` fields. Dependencies include event-rule internals, log-level-rule helpers, dynamic pointer arrays, payload helpers, MI writer support, and `run_as_generate_filter_bytecode()`. Integration role: this is the richest tracepoint rule variant and feeds both control serialization and runtime exclusion lists for userspace tracing. Risks/study notes: `get_name_pattern_exclusion_at_index()` returns `OK` even when `index >= count` and leaves the output unset, which is a visible API hazard; `create_from_payload()` has an unused `exclusions` local/free path, suggesting refactoring residue.
