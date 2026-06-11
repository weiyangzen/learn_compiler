# Research: sources/perfetto/src/trace_processor/plugins/string_functions/string_functions.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/string_functions/string_functions.h`
Purpose: declares the aggregate plugin registration entrypoint for string utilities. Important symbol: `string_functions::RegisterPlugin()`. Integration role: bundles `str_split` and strip-hex registration. Risk/study note: same pre-plugin-set lifecycle requirement as other plugins.
