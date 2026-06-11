# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_legacy.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_legacy.py`
Legacy-kernel RSS fixture without `mm_id`. It shows ambiguous attribution when one process/thread changes another process’s RSS, including a kernel thread created with `newtask`. Integration role is preserving older fallback semantics when `mm_id` is absent. Risk is inherent ambiguity: the file documents that accurate attribution is impossible, so tests lock in heuristic behavior rather than truth.
