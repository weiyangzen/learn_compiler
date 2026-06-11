# Research: sources/perfetto/protos/perfetto/trace/etw/etw.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/etw/etw.proto`
Purpose: typed payload definitions for individual ETW event kinds. Key symbols: `CSwitchEtwEvent`, `ReadyThreadEtwEvent`, memory/file I/O/stack walk/disk I/O messages; several `oneof enum_or_int` patterns preserve unknown raw numeric values alongside known enums. Dependencies: self-contained. Integration role: typed event payload layer underneath generic ETW event envelopes. Risks/study: preserving both enum and raw int branches is an explicit forward-compatibility strategy; many fields mirror Windows docs closely and should be read with that semantic model.
