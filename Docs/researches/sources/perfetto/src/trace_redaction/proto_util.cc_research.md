# Research: sources/perfetto/src/trace_redaction/proto_util.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/proto_util.cc`
- Purpose: reserializes decoded proto fields into pbzero messages without schema-specific logic.
- Important symbols: `proto_util::AppendField`, `AppendFields`.
- Dependencies: `protozero::Field`, `protozero::Message`, wire-type enum.
- Integration role: common building block for most transforms that copy untouched fields while rewriting selected ones.
- Risks/study notes: `AppendField` is effectively a local fork of protozero field serialization logic; unknown wire types are fatal.
