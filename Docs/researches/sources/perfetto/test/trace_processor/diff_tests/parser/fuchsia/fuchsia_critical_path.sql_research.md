# Research: sources/perfetto/test/trace_processor/diff_tests/parser/fuchsia/fuchsia_critical_path.sql

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/fuchsia/fuchsia_critical_path.sql`
Purpose: helper SQL to exercise the Fuchsia critical-path analysis helper. Important dependency is `INCLUDE PERFETTO MODULE sched.thread_executing_span` and the table-valued function `_thread_executing_span_critical_path(utid, trace_start(), trace_dur())`. Integration role: used by the Python Fuchsia suite to verify imported scheduler data supports higher-level analysis. Study note: it assumes the root UTID `197` is stable in the fixture.
