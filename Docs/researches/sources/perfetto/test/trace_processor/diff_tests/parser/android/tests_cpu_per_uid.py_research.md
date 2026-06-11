# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_cpu_per_uid.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_cpu_per_uid.py`
Purpose: parser tests for `cpu_per_uid_data` packets. Important symbols: `cluster_count`, repeated `uid` and `total_time_ms`, resulting counter track names `CPU for UID <uid> CL<cluster>`, and malformed-packet behavior. Dependencies/integration: pure `TextProto` parser test over counter materialization. Risks/study notes: malformed inputs are not rejected wholesale; the expected output shows partial accumulation from available values, which is an important resilience contract.
