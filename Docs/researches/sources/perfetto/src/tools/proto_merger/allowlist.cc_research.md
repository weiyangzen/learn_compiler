# Research: sources/perfetto/src/tools/proto_merger/allowlist.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/proto_merger/allowlist.cc`
Purpose: implementation for converting a root descriptor plus field-path allowlist into a recursive structural allowlist of messages, fields, oneofs, and enums. Important symbols are `SplitFieldPath`, `ResolveMessageForDescriptor`, `AllowlistEnum`, `AllowlistField`, and `AllowlistFromFieldList`; integration role is selection logic for proto schema reduction/merging workflows; risks/study notes: intermediate path segments must be message-typed or it errors, and allowing a message field recursively pulls in all of its dependent fields/types.
