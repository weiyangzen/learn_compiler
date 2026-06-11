# Research: sources/perfetto/test/trace_processor/diff_tests/parser/json/tests.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/json/tests.py`
Large JSON trace-event parser regression suite. It covers string/numeric coercion for `pid/tid/ts/dur/tts/tdur`, ordering/nesting of `X/B/E/I/R/i/b/e` phases, metadata events (`M`), counters (`C`), async IDs including `id2` global/local string/int forms, thread-state (`T`), trailing commas/incomplete JSON tolerance, sort-index hints, and pid/tid zero behavior. Dependencies are the diff-test harness plus Perfetto SQL modules such as `slices.with_context`; the tests exercise tables like `slice`, `thread_or_process_slice`, `flow`, `counter`, `thread_state`, `sched`, `process`, and `args`. Integration role is effectively the contract for Chrome trace JSON ingestion. Risks are very high because many tests encode permissive behavior on malformed inputs and omission cases; parser refactors can regress edge-case compatibility easily. Study note: this file doubles as a feature matrix for supported trace-event semantics.
