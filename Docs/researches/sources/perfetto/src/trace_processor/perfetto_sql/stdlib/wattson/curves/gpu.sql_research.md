# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/gpu.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/gpu.sql`
Purpose: exposes device-specific GPU power curves from the plugin intrinsic. Important symbols: `_gpu_device_curves` wraps `__intrinsic_wattson_curves_gpu()`. Dependencies/integration: filtered and indexed in `wattson.curves.utils`, then joined by GPU freq/power-state estimation. Risks/study notes: this file contributes no validation or reshaping, so device naming consistency with `_wattson_device` is critical.
