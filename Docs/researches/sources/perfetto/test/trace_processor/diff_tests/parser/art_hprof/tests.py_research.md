# Research: sources/perfetto/test/trace_processor/diff_tests/parser/art_hprof/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/art_hprof/tests.py`
Purpose: broad smoke coverage for HPROF heap graph import, including classes, objects, references, primitive fields, strings, primitive array blobs/JSON, hashing, and NULL-safe intrinsics. Important symbols are the `heap_graph_*` tables plus `__intrinsic_heap_graph_array` and `__intrinsic_heap_graph_array_json`; the tests also pin semantic details like reference-kind classification and `graph_sample_ts`. Dependency is the binary `test-dump.hprof` fixture through `DataPath`. Risks/study notes: expectations are fixture-heavy and schema-coupled, and the primitive test intentionally locks in current formatting behavior for edge values like `Inf` and the `NaN` path.
