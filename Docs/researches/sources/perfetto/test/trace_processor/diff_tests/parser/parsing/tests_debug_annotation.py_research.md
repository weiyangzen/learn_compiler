# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_debug_annotation.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_debug_annotation.py`
Single test for interned debug annotation string values in track-event protos. It sets up incremental state, interns an annotation name and string, emits a thread instant `track_event`, and checks `EXTRACT_ARG(..., 'debug.key')`. Integration role is coverage for interning resolution in debug annotations rather than general slice import. Risk: only string-value IID is tested; other annotation types are out of scope here.
