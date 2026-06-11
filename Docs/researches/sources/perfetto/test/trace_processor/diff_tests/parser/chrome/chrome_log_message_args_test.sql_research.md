# Research: sources/perfetto/test/trace_processor/diff_tests/parser/chrome/chrome_log_message_args_test.sql

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/chrome/chrome_log_message_args_test.sql`
Purpose: helper query that extracts flattened Chrome `track_event.log_message.*` args from `slice.arg_set_id`. Important functions are `EXTRACT_ARG` over message, function name, file name, and line number. Integration role: used by Python diff tests to validate Chrome log-message arg materialization. Risk is schema-name coupling: any arg key rename breaks this query directly.
