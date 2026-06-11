# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/stacks/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/stacks/tests.py`
Purpose: tests `stacks.symbolization_candidates`, which extracts modules/build IDs/relative PCs needing symbolization from stack/profile data. Important symbols are `_stacks_symbolization_candidates`, heap-profile vs perf-profile synthetic traces, `breakpad_module_id`, and repeated rows across different `upid`s from shared mappings. Dependencies are inline `TextProto` profile packets, clock snapshots, interned strings/mappings/frames/callstacks, and the stdlib module. Integration role is to validate normalization of module path, build ID encoding, and candidate enumeration across profile sources. Risks/study notes: the heap-profile test shows nontrivial build-ID byte escaping and breakpad-ID derivation, so format regressions would surface here.
