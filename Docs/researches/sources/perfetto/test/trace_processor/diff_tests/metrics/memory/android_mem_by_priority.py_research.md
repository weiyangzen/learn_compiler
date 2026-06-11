# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_mem_by_priority.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_mem_by_priority.py`
Purpose: synthetic RSS/OOM-score trace for memory-by-priority breakdown. Important symbols: member ids `file_member`, `anon_member`, `swap_member`; `add_rss_stat`; `add_oom_score_update` flipping process 3/4 between low and high priority buckets. Dependencies/integration: feeds `android_mem`. Risks/study notes: early RSS samples occur before OOM score is known and comments say they should be ignored in breakdowns; timeline explicitly tests bucket migration over time.
