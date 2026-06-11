# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/trigger_metadata_test.sql

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/trigger_metadata_test.sql`
Minimal query selecting `str_value` from `metadata` where `name = 'trace_trigger'`. Integration role is verifying which trigger name becomes canonical metadata when trigger packets are present. Risk is low, but it intentionally encodes “last/selected trigger” behavior without exposing timestamps.
