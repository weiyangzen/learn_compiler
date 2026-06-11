# Research: sources/perfetto/test/trace_processor/diff_tests/parser/translated_args/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/translated_args/tests.py`
- Purpose: tests for translation-table-driven argument decoding and renamed track/slice output.
- Important symbols: `TranslatedArgs(TestSuite)`, use of `chrome_args_test.sql`, plus targeted queries for `slice.name` and process/process-counter track names.
- Dependencies/integration: validates translation of Java class names, Chrome histogram/user/performance-mark/trigger data, native symbols, and process track renaming.
- Risks/study notes: strongest contract is in flattened `args`; this is where translation-table payloads become user-visible SQL data.
