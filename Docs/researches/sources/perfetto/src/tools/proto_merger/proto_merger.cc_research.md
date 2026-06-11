# Research: sources/perfetto/src/tools/proto_merger/proto_merger.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/proto_merger/proto_merger.cc`
- Core merge algorithm for reconciling downstream/input proto definitions with an upstream source-of-truth proto plus a structured allowlist.
- Important symbols: generic lookup/deletion helpers, `MergeEnum`, `MergeField`, `MergeFields`, `MergeRecursive`, and top-level `MergeProtoFiles`.
- Dependencies: `ProtoFile`, `Allowlist`, Perfetto status/logging/string helpers.
- Integration role: policy engine of the tool. It keeps comments/names/labels from upstream, preserves many downstream options/types, and records removed items in `deleted_*`.
- Risks/study notes: type changes are mostly hard errors, with a narrow `EndsWith("Atom")` exception for package aliasing; field options are always taken from input, so new upstream options are silently dropped; allowlisting a missing container type does not blindly pull all descendants, because recursive fake-input merging still checks nested allowlist entries.
