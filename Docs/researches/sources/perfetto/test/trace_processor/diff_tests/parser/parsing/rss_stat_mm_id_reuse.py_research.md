# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id_reuse.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id_reuse.py`
RSS fixture for pid and mm-struct reuse after process death. It frees `parent_process`, creates a new task reusing tid 10 and mm `0x1234`, then emits a new RSS event that should belong to `new_process`. Integration role is lifecycle reset coverage for both pid and mm ownership maps. Risk: stale state could merge old/new processes silently.
