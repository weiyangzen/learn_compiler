# Research: sources/lttng-tools/include/lttng/condition/event-rule-matches.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/condition/event-rule-matches.h`
Purpose: public trigger-condition API for “event rule matches”, tying a `lttng_event_rule` to trigger execution and optional captured event-expression values. Important symbols: constructor/getter APIs for the condition, capture-descriptor append/count/index accessors, and `lttng_evaluation_event_rule_matches_get_captured_values()` with its dedicated status enum (`OK/NONE/INVALID`). Dependencies: base trigger/evaluation headers, event-rule API, forward-declared `lttng_event_expr` and `lttng_event_field_value`. Integration role: this is the public bridge between trigger conditions, event-expression capture, and notification actions; it establishes ownership/lifetime rules for borrowed rules, descriptors, and captured arrays. Risks/study notes: correctness depends heavily on type preconditions and descriptor/value index alignment; callers must handle “no captures” distinctly from errors, and capture support may vary by event rule (`UNSUPPORTED` when appending descriptors).
