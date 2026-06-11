# Research: sources/perfetto/src/trace_processor/importers/perf/perf_tracker.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_tracker.h`
Purpose: declares the perf-specific tracking/factory service used during tokenization and later parsing. Important symbols: `AuxTokenizerRegistration`, `AuxDataTokenizerFactory`, tokenizer registration/creation APIs, simpleperf file import, and mapping creation helpers. Dependencies/integration: constructed by `PerfDataTokenizer` and exposed to AUX/token parsing code. Risks/study notes: extension points are explicit here; external registrations can alter AUX parsing behavior without modifying the tokenizer core.
