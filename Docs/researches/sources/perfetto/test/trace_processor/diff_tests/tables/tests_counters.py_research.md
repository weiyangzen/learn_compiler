# Research: sources/perfetto/test/trace_processor/diff_tests/tables/tests_counters.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/tables/tests_counters.py`
Purpose: counter-table specific regression suite. Important coverage includes `counter` row filtering, window-function duration derivation, `machine_id` propagation via `TraceInjector`, `cpu_counter_track` contents, `args` rows for CPU stat tracks, and `extract_arg(arg_set_id, 'utid')`. Dependencies are diff-test harness objects plus the local synthetic trace scripts and standard fixtures like `memory_counters.pb`. Integration role: validates both logical counter queries and schema population for counter-related track tables in single- and multi-machine traces. Risks: tests encode exact row counts and track id layouts, so schema generation or implicit track ordering changes may break them.
