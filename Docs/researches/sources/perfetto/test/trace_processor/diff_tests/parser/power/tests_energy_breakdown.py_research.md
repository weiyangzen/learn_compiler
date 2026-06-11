# Research: sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_energy_breakdown.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_energy_breakdown.py`
Android energy-estimation breakdown tests. It checks track metadata (`dimension_arg_set_id` and `source_arg_set_id`) for consumer IDs/types/ordinals, counter event values, per-UID breakdown tracks, and machine-id propagation through `TraceInjector`. Integration role is validating specialized power-estimation tables use standard track/counter schemas with dimensions. Risk: strong dependence on arg-key naming such as `energy_consumer_id`, `consumer_type`, and `uid`.
