# Research: sources/perfetto/src/trace_processor/plugins/wattson/plugin.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/wattson/plugin.cc`
Purpose: registers five static table functions exposing embedded Wattson curve datasets. Important symbols: column `ColumnSpec` constants (`kInt`, `kDouble`, `kStr`), `MakeSpec`, and `WattsonPlugin::RegisterStaticTableFunctions`. Dependencies include generated blob headers, `WattsonCurvesTableFunction`, `StringPool`, and dataframe specs. Integration role: runtime catalog for intrinsic tables `__intrinsic_wattson_curves_{cpu_1d,cpu_2d,gpu,l3,tpu}`. Risks: schema definitions here must stay aligned with both CSV generator schemas and runtime parser expectations; registration uses manual function-local static instead of macro due to build/linker issues. Study notes: all columns are declared non-null/unsorted/duplicate-allowing.
