# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_flow_event_queuing_delay_general_validation_test.sql

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_flow_event_queuing_delay_general_validation_test.sql`
- Purpose: validation query for `chrome/scroll_flow_event_queuing_delay.sql`, checking aggregate sanity rather than exact per-row output.
- Important configuration: counts total scroll updates, total flow-event steps, janky steps, and unique steps from `scroll_flow_event_queuing_delay`.
- Dependencies/integration: comments encode expected cardinalities for the example trace and explain the reasoning.
- Risks/study notes: this is a robust high-level invariant test; failures indicate broad logic regressions rather than formatting changes.
