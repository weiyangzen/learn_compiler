# Research: sources/perfetto/src/trace_processor/importers/etw/etw_module.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_module.h`
Purpose: declaration of the ETW proto importer module base class. It exposes `ParseEtwEventData` as a virtual extension point for downstream implementations.
Integration: used by the fuller ETW module implementation to plug into proto import. Study note: method is virtual but not pure, enabling the minimal no-op base.
