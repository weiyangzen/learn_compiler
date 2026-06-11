# Research: sources/perfetto/src/trace_processor/importers/perf/perf_tracker.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_tracker.cc`
Purpose: bridges parsed perf constructs into Perfetto storage/mapping/symbol subsystems and owns the AUX-tokenizer factory registry. Important symbols: constructor registration of `SpeTokenizer`, `CreateAuxDataTokenizer`, `AddSimpleperfFile2`, `CreateKernelMemoryMapping`, `CreateUserMemoryMapping`, and private `AddMapping`. Dependencies/integration: depends on symbol/mapping/registered-file trackers, storage tables, and simpleperf file-feature protos. Risks/study notes: unsupported AUX types fall back to the dummy discard tokenizer, some DSO kinds are intentionally ignored, kernel kallsyms mappings receive special exact-offset handling, and huge all-address-space BPF mappings are dropped as noise.
