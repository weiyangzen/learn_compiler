# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/cpu_1d.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/cpu_1d.sql`
Purpose: exposes device-specific 1D CPU power curves from the Wattson plugin intrinsic. Important symbols: `_device_curves_1d` is a direct wrapper around `__intrinsic_wattson_curves_cpu_1d()`. Dependencies/integration: consumed by `wattson.curves.utils` for device filtering and LUT normalization. Risks/study notes: schema is implicit here and enforced only by consumers; if the intrinsic changes shape, downstream SQL breaks without local guards.
