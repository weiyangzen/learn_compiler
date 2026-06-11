# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/slices_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/slices_tests.py`
- Purpose/integration: validates `slice_is_ancestor` against the generated `nested_slices_trace.py` fixture by self-joining `slice` and checking ancestor relations across names.
- Risks/study notes: this test distinguishes structural ancestry from mere timestamp containment; cross-track overlap must not produce ancestry.
