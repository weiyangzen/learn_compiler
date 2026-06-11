# Research: sources/perfetto/src/trace_redaction/proto_util.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/proto_util.h`
- Purpose: declares generic field-copy helpers for protozero-based transforms.
- Important symbols: `AppendField`, `AppendFields`.
- Dependencies: protozero field/message headers.
- Integration role: small shared utility layer reducing repetitive packet-copy code across transforms.
- Risks/study notes: `AppendFields` copies raw embedded-message bytes wholesale, so callers must only use it when structural preservation is intended.
