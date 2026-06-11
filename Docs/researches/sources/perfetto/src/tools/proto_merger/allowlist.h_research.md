# Research: sources/perfetto/src/tools/proto_merger/allowlist.h

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/proto_merger/allowlist.h`
Purpose: declaration of the `Allowlist` data model and `AllowlistFromFieldList`. Important structures are `Allowlist::Message`, `Oneof`, and the top-level `messages/enums` maps; integration role is a schema-pruning representation shared with the broader proto-merger tool; study note: oneof membership is tracked by field number under the oneof name, matching descriptor semantics rather than source-order semantics.
