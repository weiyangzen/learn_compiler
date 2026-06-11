# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_after_free.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_after_free.py`
Synthetic trace for `rss_stat` behavior when an `mm_struct` ID is reused after process death by another thread. It associates process 10 with `mm_id=0x1234`, frees the process, then emits a later event on tid 11 reusing that mm ID, which should not back-attribute to the dead process. Integration role is guarding lifecycle cleanup in RSS attribution. Risk: correctness depends on process-free ordering and mm-id cache invalidation.
