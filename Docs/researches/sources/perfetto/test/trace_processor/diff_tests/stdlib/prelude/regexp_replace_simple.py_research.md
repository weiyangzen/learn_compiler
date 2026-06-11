# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/regexp_replace_simple.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/regexp_replace_simple.py`
- Purpose/integration: smoke tests for `REGEXP_REPLACE_SIMPLE`, covering basic replacement, no-op replacement, and the empty-pattern interpolation case.
- Risks/study notes: the empty-pattern result (`|a|b|c|d|e|`) is the notable semantic edge; this file is tiny but fixes that behavior explicitly.
