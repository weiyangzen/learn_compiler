# Research: sources/perfetto/src/trace_processor/util/trace_type.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/trace_type.h`
Purpose: declaration of trace type enum and detection helpers.

Important symbols/configuration: `TraceType` enumerates container, proto, text, Android, ART, tar, and unknown formats. `kGuessTraceMaxLookahead` is 128 bytes. Public APIs are `GuessTraceType`, `TraceTypeToString`, and `IsContainerTraceType`.

Dependencies/integration: shared header for trace ingestion code to classify incoming data.

Risks/study notes: enum is not scoped, so names live directly in the namespace. Any new format requires synchronized updates to enum, string conversion, container classification, and detector ordering.
