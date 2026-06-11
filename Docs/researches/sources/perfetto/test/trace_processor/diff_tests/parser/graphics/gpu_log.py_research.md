# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_log.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_log.py`
Purpose: minimal synthetic GPU log fixture. It emits several `add_gpu_log` events across severities and tags to feed parser tests elsewhere. Dependency is `synth_common` only. Study note: timestamps are tiny and one timestamp is reused, which is useful for checking stable ordering if needed.
