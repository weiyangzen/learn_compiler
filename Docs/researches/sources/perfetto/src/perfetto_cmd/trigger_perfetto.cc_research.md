# Research: sources/perfetto/src/perfetto_cmd/trigger_perfetto.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/trigger_perfetto.cc`
- Purpose: minimal CLI for sending activation triggers without full tracing capabilities.
- Important symbols: `TriggerPerfettoMain`, local `PrintUsage`, `opterr = 0` to suppress getopt hard failures, and tolerant parsing of unknown options.
- Dependencies/integration: constructs `TriggerProducer` on a task runner and exits based on callback success. Designed for app-facing forward/backward compatibility.
- Risks/study notes: intentionally ignoring unknown arguments preserves API compatibility across Android versions but can hide user mistakes; trigger names are simply all non-option argv tail values.
