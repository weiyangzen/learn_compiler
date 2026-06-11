# Research: sources/perfetto/src/trace_processor/plugins/time_functions/plugin.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/time_functions/plugin.cc`
Purpose: plugin glue registering time scalar functions and the `VALUE_AT_MAX_TS` aggregate. Important symbols: `TimeFunctionsPlugin::RegisterFunctions`, `RegisterAggregateFunctions`, and `RegisterPlugin()`. Dependencies are `ClockConverter` from `trace_context_` and the inline/header implementations. Integration role: supplies user data for clock conversion functions and bundles all time utilities under one plugin. Risk: assumes `trace_context_->clock_converter` is valid for the connection lifetime.
