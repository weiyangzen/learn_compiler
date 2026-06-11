# Research: sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/generic_ftrace_tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/generic_ftrace_tests.py`
Purpose: smoke-tests the newer dense generic-event ftrace encoding by asserting raw-event names and flattened args. Important schema is `raw join args using (arg_set_id)` and the event set includes both repeated single-arg events and multi-arg `hrtimer_init`. Dependency is a binary `ftrace_dense_generic.pftrace` fixture. Study note: this is mainly an import-shape test for generic events rather than a scheduling or slice test.
