# Research: sources/perfetto/src/trace_processor/plugins/ancestor/ancestor.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor.cc`
Implements ancestor traversal for slice rows and stack-profile-callsite rows, then registers both as static table functions. Core logic is template `GetAncestors`, which walks `parent_id()` links, appends row numbers, then reverses to restore sorted/id order before materializing either `SliceSubsetTable` or `AncestorStackProfileCallsiteTable`. Risks are minimal validation beyond `TryCastId`, dependence on parent chains being acyclic, and duplicated row-copy code that must stay aligned with generated table schemas.
