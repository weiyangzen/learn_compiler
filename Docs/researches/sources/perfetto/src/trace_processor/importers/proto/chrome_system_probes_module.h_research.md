# Research: sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_module.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_module.h`
Declares the Chrome-only system-probes module and embeds a `ChromeSystemProbesParser`. The comment explains the architectural split: avoid pulling full system-probe parsing into Chrome-focused builds. Integration role is module registration into proto-importer field dispatch. API surface is minimal: constructor plus `ParseTracePacketData`.
