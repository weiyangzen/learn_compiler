# Research: sources/perfetto/src/trace_processor/plugins/wattson/wattson.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/wattson/wattson.h`
Purpose: declares the Wattson plugin entrypoint and documents why it avoids global-constructor registration. Important symbol: `wattson::RegisterPlugin()`. Integration role: bootstrap hook for embedded power-curve tables. Study note: comment highlights current build/linker constraints around `PERFETTO_TP_REGISTER_PLUGIN`.
