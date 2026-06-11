# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_long_tasks_delaying_input_processing_compare_default_test.sql

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_long_tasks_delaying_input_processing_compare_default_test.sql`
- Purpose: SQL diff test ensuring the default Chrome input-processing-delay metric behaves consistently when both LongTask and top-level tracing are present.
- Important configuration: runs `chrome/chrome_tasks_delaying_input_processing.sql` with argument `duration_causing_jank_ms = 4`, then selects `full_name`, `duration_ms`, `slice_id`.
- Dependencies/integration: intended to be compared against a separate LongTask-specific test mentioned in comments.
- Risks/study notes: comments explain the test oracle: identical task selection under dual-source input conditions.
