# Research: sources/perfetto/test/trace_processor/diff_tests/parser/fs/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/fs/tests.py`
Purpose: regression coverage for filesystem `f2fs_iostat` and latency counter imports. Important schema is just `counter` joined to `counter_track`, with expectations stored in external golden files. Dependencies are textproto fixtures. Study note: the tests validate emitted counter naming/timestamps/values, not higher-level metrics.
