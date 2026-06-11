# Research: sources/perfetto/src/trace_processor/importers/proto/profile_module.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/profile_module.cc`
- Purpose: main proto importer module for profiling data: streaming CPU profiles, `perf_sample`, heap/profile packets, module symbols, and smaps.
- Key symbols: `AddCounterSet`; constructor `RegisterForField(...)`; `TokenizeStreamingProfilePacket` resolves root timestamps early and forwards whole packets through the sorter; `ParseStreamingProfilePacket`, `ParsePerfSample`, `ParseProfilePacket`, `ParseModuleSymbols`, `ParseSmapsPacket`, `OnEventsFullyExtracted`.
- Dependencies/integration: deeply connected to `ClockTracker`, `ProcessTracker`, `StackProfileSequenceState`, `ProfilePacketSequenceState`, `PerfSampleTracker`, `MappingTracker`, `ArgsTranslationTable`, `StatsTracker`, and profiler tables. This is the bridge from trace packet proto payloads into storage rows such as `cpu_profile_stack_sample`, `perf_sample`, `perf_counter_set`, heap allocation, symbol, and smaps tables.
- Risks: tokenization/parsing timestamp split is subtle and sequence-state-sensitive; missing or invalid interned callstacks/mappings increment stats and often drop data; `ParseModuleSymbols` only annotates frames if mappings and addresses line up; heap-profile handling has many producer-compatibility branches (`self_max`, sampling interval proxy, buffer-corruption stats).
- Study notes: this file is the profiling ingestion hub; to understand behavior, trace one path at a time: streaming samples, perf counters, then heap dumps.
