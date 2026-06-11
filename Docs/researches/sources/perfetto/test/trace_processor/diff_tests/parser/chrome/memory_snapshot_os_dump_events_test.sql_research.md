# Research: sources/perfetto/test/trace_processor/diff_tests/parser/chrome/memory_snapshot_os_dump_events_test.sql

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/chrome/memory_snapshot_os_dump_events_test.sql`
Purpose: helper query for Chrome memory snapshot OS-dump validation by joining `process`, `memory_snapshot`, `process_counter_track`, and `counter`. Important outputs are `private_footprint_kb`, `peak_resident_set_kb`, `detail_level`, and `is_peak_rss_resettable` from args. Integration role: tests that snapshot timestamps line up with per-process counter samples. Study note: the query relies on timestamp equality joins, so it is sensitive to any import-side timestamp normalization change.
