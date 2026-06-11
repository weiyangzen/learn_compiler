# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_rss_stats.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_rss_stats.py`
Wrapper test suite around the RSS synthetic fixtures. It verifies final process counter rows for mm-id, clone, reuse, legacy, exit-mm, and after-free scenarios. Dependencies are the fixture generators in sibling files plus `process_counter_track`/`process` joins. Integration role is the direct output contract for RSS attribution logic. Risk: assertions are intentionally narrow and can miss intermediate bad state so long as final rows match.
