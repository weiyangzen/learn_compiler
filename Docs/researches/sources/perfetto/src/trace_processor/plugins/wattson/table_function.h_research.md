# Research: sources/perfetto/src/trace_processor/plugins/wattson/table_function.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/wattson/table_function.h`
Purpose: declaration of the reusable Wattson blob-backed static table function. Important symbols: constructor parameters (`StringPool`, table name, `DataframeSpec`, blob pointer/size) and `BuildDataframe()`. Integration role: lets `plugin.cc` instantiate one table function per curve type. Risk: header explicitly documents no caching, so repeated queries pay decompression cost unless callers materialize results. Study note: blob format contract is summarized here and must match the Python generator.
