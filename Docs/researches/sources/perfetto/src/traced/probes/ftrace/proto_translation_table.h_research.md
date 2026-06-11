# Research: sources/perfetto/src/traced/probes/ftrace/proto_translation_table.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/proto_translation_table.h`
Purpose: declares the data model and public API for ftrace format translation. `GroupAndName` is the canonical event key; `ProtoTranslationTable` stores ID-indexed events, name/group lookup maps, common fields, header spec, compact sched metadata, and dynamic generic-event descriptor state.

Important symbols/configuration: `kGenericEvtProtoMinPbFieldId` reserves a high proto field-id range for runtime-created events; `CreateGenericEvent`/`CreateKprobeEvent` extend the table after startup; `LookupTraceString` consults parsed `printk_formats`; `EventFilter` is a compact enable-bitset abstraction for CPU readers. Integration role: central lookup/metadata service used by ftrace setup and decoding paths. Study note: the class mixes immutable startup metadata with mutable dynamic-probe state, so lifecycle assumptions matter.
