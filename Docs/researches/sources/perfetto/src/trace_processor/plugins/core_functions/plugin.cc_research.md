# Research: sources/perfetto/src/trace_processor/plugins/core_functions/plugin.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/core_functions/plugin.cc`
Registers the `LAST_NON_NULL` window function through `RegisterWindowFunctions`. Integration role is centralizing window-function exposure into the plugin system instead of direct sqlite registration. Risk is low; all behavior is delegated to `window_functions.h`.
