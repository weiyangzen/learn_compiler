# Research: sources/lttng-tools/include/lttng/event-rule/event-rule.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/event-rule/event-rule.h`
Purpose: minimal public base API for opaque event rules. Important symbols: `lttng_event_rule_type`, `lttng_event_rule_status`, `lttng_event_rule_get_type()`, and destroy. Dependencies: export layer only. Integration role: umbrella type shared by all specialized event-rule headers; public consumers primarily use downcast-by-type patterns via specialized APIs. Risks/study notes: enum numeric values are not sequential in declaration order, implying compatibility/history constraints; this header intentionally hides all implementation/storage details.
