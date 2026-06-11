# Research: sources/perfetto/test/trace_processor/diff_tests/parser/atrace/tests_error_handling.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/atrace/tests_error_handling.py`
Purpose: negative-path atrace tests for malformed print events plus instant-event attribution. Important symbols are bad-print fixtures and the zero-duration `slice` rows joined to thread or process tracks. Dependencies are shared synthetic atrace scripts and bad textproto/systrace fixtures. Study note: this suite verifies the parser drops only the broken events and keeps valid neighbors.
