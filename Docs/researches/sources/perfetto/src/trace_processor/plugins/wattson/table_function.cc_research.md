# Research: sources/perfetto/src/trace_processor/plugins/wattson/table_function.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/wattson/table_function.cc`
Purpose: implements the generic static table function that decompresses and materializes one Wattson curve blob into a dataframe on demand. Important symbols: `WattsonCurvesBlobReader`, `BuilderTypeFor`, `WattsonCurvesTableFunction::Cursor`, and `BuildDataframe`. Dependencies include gzip decompression, `AdhocDataframeBuilder`, `StringPool`, dataframe specs, and little-endian assumptions. Integration role: runtime half of the build-time blob format defined by `gen_wattson_curves.py`. Risks: every `Run` fully decompresses and rebuilds the dataframe with no caching; parser uses `PERFETTO_CHECK` heavily, so malformed blobs crash rather than return clean SQL errors; only `Int64`, `Double`, and `String` column types are supported. Study notes: string-table entries are interned first and referenced by index; builder disables auto-id because `StaticTableFunctionModule` synthesizes its own hidden PK.
