# Research: sources/sysprof/src/libsysprof/tests/test-list-functions-by-weight.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-functions-by-weight.c`
- Callgraph-based utility that scores symbols by occurrence “weight” while avoiding double-counting repeated symbols along a single ancestry path.
- Important logic: `seen_symbol()` checks `summary` identity in ancestor chain; `augment_cb()` increments summary augments for unique ancestors.
- Study note: illustrates one way Sysprof’s callgraph summary nodes can support custom aggregation semantics beyond raw sample counts.
