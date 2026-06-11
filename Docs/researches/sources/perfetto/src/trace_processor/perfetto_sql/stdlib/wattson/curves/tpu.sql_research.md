# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/tpu.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/tpu.sql`
Purpose: exposes device-specific TPU power curves from the plugin intrinsic. Important symbols: `_tpu_device_curves` wraps `__intrinsic_wattson_curves_tpu()`. Dependencies/integration: filtered in `curves/utils.sql` and joined against TPU frequency/request counts. Risks/study notes: like the other intrinsic wrappers, correctness depends entirely on plugin-provided schema and device labeling.
