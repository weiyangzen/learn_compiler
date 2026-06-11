# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/pprof_functions_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/pprof_functions_tests.py`
- Purpose/integration: validates stack/profile binary helpers `CAT_STACKS`, `STACK_FROM_STACK_PROFILE_CALLSITE`, `STACK_FROM_STACK_PROFILE_FRAME`, and `EXPERIMENTAL_PROFILE`; outputs are asserted as serialized proto payloads via `BinaryProto` and `PrintProfileProto`.
- Risks/study notes: these are ABI-like tests for binary encoding and stack ordering, not just SQL text output; sample aggregation, default sample types, and annotated frame labeling are all visible compatibility points.
