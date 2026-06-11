# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_counters.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_counters.py`
Purpose: synthetic GPU counter descriptor/value fixture covering unit parsing, missing specs, skipped `NONE` denominators, and numerator-only units. Important configuration is the set of descriptor constants and `add_gpu_counter_spec` calls before sample emission. Integration role: tests how the graphics parser names tracks and interprets units even when metadata is incomplete. Risk/study note: counters without specs are emitted intentionally, so parser code must handle both described and undescribed streams.
