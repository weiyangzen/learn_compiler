# Research: sources/perfetto/src/trace_processor/importers/proto/v8_module.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/v8_module.h`
Purpose: declares the V8 importer module and its parsing helpers. The comments frame it as the owner of V8 isolate/code table population.

Important symbols: templated `GetUtid`, `GetDefaultTid`, per-packet parse helpers, `v8_tracker_`, and `isolate_to_pid_` cache. Study note: because `TokenizePacket` is a no-op, this module is parse-driven and depends on generic proto packet extraction elsewhere.
