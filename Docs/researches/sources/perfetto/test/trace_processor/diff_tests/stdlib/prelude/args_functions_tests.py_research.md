# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/args_functions_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/args_functions_tests.py`
- Purpose/integration: validates prelude arg helpers `extract_arg`, `display_value`, and `__intrinsic_arg_set_to_json` using synthetic `track_event.debug_annotations`; covers scalar types, pointers, bools, nested dicts, arrays, missing keys, and order preservation.
- Risks/study notes: JSON key order is intentionally asserted, so reserialization changes can break consumers; pointer formatting (`0xbeef` style) and the distinction between missing vs present-NULL-like values are also pinned here.
