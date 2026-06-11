# Research: sources/perfetto/src/trace_processor/importers/proto/deobfuscation_module.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/deobfuscation_module.h`
Declares the deobfuscation packet module with packet parsing and two helpers: raw blob storage and incremental mapping-table construction. The header comment hints at a design question around `TokenizePacket` vs direct parse-time handling. Integration role is importer-level ingestion; semantic rewriting mostly happens later in `DeobfuscationTracker`. Study note: `context_` is mutable shared state, so ordering with other profilers/parsers matters.
