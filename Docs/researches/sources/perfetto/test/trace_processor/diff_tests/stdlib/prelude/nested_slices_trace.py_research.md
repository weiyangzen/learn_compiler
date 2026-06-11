# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/nested_slices_trace.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/nested_slices_trace.py`
- Purpose/integration: fixture generator script using `synth_common.create_trace()` to emit a tiny serialized trace with two tracks and nested slices; consumed by slice ancestry tests.
- Risks/study notes: `ms_to_ns` is imported but unused; the important structural detail is that one slice nests within another on the same track while a similarly timed slice on a different track should remain unrelated.
