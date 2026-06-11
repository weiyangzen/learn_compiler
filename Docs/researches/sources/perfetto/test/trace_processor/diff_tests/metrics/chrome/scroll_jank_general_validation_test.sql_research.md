# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_jank_general_validation_test.sql

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_jank_general_validation_test.sql`
- Purpose: sanity/invariant validation for `chrome/scroll_jank.sql`.
- Important configuration: computes counts, total scroll duration, non-coalesced update counts/durations, janky proportions, and `avg_vsync_interval`.
- Dependencies/integration: comments describe the specific gesture IDs and manual expectations used as the oracle.
- Risks/study notes: this test documents the metric’s semantics well, especially that only valid begin/end pairs and non-coalesced updates count.
