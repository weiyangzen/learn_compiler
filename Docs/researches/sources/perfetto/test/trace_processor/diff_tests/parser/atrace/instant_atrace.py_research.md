# Research: sources/perfetto/test/trace_processor/diff_tests/parser/atrace/instant_atrace.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/atrace/instant_atrace.py`
Purpose: synthetic fixture for thread-scoped instant atrace events using `I|pid|name`. It uses sched switches to establish active threads before each print event. Integration role is parser coverage for zero-duration thread-track slices. Risk is low; the file is intentionally minimal and only covers attribution, not nested slice behavior.
