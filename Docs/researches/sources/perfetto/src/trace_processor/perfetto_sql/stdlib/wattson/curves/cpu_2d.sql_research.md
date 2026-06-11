# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/cpu_2d.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/curves/cpu_2d.sql`
Purpose: exposes device-specific 2D CPU power curves from the plugin intrinsic. Important symbols: `_device_curves_2d` wraps `__intrinsic_wattson_curves_cpu_2d()`. Dependencies/integration: later used to derive 2D power LUTs, interconnect curves, DSU dependency sets, and default dependency votes. Risks/study notes: all semantics for `dep_policy`, `dep_freq`, `static`, and `interconnect` are external to this file; malformed intrinsic data would propagate broadly.
