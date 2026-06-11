# Research: sources/perfetto/src/trace_processor/plugins/string_functions/replace_numbers_function.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/string_functions/replace_numbers_function.h`
Purpose: public declaration and detailed contract for `__intrinsic_strip_hex`. Important symbols: `RegisterStripHexFunction` and test-visible `SqlStripHex`. Integration role: lets other plugin code register the function directly and unit tests bypass SQL. Risk: comments promise specific replacement semantics, so implementation drift would be user-visible. Study note: `TraceProcessorContext*` parameter is currently unused in implementation.
