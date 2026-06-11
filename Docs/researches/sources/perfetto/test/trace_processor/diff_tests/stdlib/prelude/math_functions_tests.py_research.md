# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/math_functions_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/math_functions_tests.py`
- Purpose/integration: simple UDF smoke tests for `LN`, `TRUNC`, `CEIL`, `POW`, `EXP`, and `SQRT`, all executed against empty traces so only SQL function semantics matter.
- Risks/study notes: the main contract is NULL-on-invalid coercion rather than exceptions; this file is more about SQLite/UDF compatibility than Perfetto-specific data flow.
