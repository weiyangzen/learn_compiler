# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/traced/stats.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/traced/stats.py`
Purpose: validates traced-service statistics derived from clone-trigger and buffer-cloned events. Important symbols are reusable `BASE_TRACE`, `CLONE_TRIGGERED`, `CLONE_STARTED`, `CLONE_DONE` fragments and output views `traced_clone_flush_latency` / `traced_trigger_clone_flush_latency`. Dependencies are inline `TextProto` service packets, trace UUID metadata, and the `traced.stats` stdlib module. Integration role is regression coverage for latency derivation from service events, including missing-event cases that should yield empty outputs. Risks/study notes: `machine_id` and `trace_id` remain `0` in all expectations, so identity extraction is either stubbed or intentionally outside this test’s scope.
