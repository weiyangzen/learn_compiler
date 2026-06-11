# Research: sources/perfetto/test/trace_processor/diff_tests/parser/collapsed_stack/tests_collapsed_stack.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/collapsed_stack/tests_collapsed_stack.py`
Purpose: smoke-tests the collapsed-stack profile importer. Important schema is `__intrinsic_aggregate_profile`, `__intrinsic_aggregate_sample`, and the `callstacks.stack_profile` helper used to recover frame names from callsites. Dependencies are simple text fixtures under `DataPath`. Study note: the tests pin comment-stripping behavior and numeric aggregation, not just parser acceptance.
