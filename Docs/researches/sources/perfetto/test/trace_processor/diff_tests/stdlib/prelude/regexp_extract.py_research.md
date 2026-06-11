# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/regexp_extract.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/regexp_extract.py`
- Purpose/integration: exercises `REGEXP_EXTRACT` on matching, repeated calls, no-match, and optional-group cases with no trace dependency.
- Risks/study notes: the most interesting contract is optional-group behavior: when the optional capture is absent, the function returns the full match (`"ac"`), not `NULL`, which is easy to miss.
