# Research: sources/sysprof/src/libsysprof/tests/test-leak-detector.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-leak-detector.c`
- Leak-analysis CLI that detects leaked allocations, builds a filtered record model, and renders a categorized callgraph over those allocations.
- Important flow: `_sysprof_document_get_allocations()`, `sysprof_leak_detector_detect()`, `_sysprof_document_bitset_index_new()`, and per-node byte aggregation in `Augment`.
- Risks/study notes: depends on private leak-detector and bitset-index internals; useful for studying how allocation records are transformed into higher-level analyses.
