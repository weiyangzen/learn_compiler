# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_proto_clone.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/windowmanager_proto_clone.cc`
Purpose: clones WM protobufs while pruning recursive child submessages so stored blobs stay local to a node/snapshot. Important symbols are `CloneEntryProtoPruningChildren`, `CloneRootWindowContainerProtoPruningChildren`, `CloneWindowContainerChildProtoPruningChildren`, recursive `Clone*PruningChildren` helpers, and generic `CloneField`. Dependencies are protozero decoders/builders and the WM/server pbzero schemas. Integration role is central: both snapshot rows and flattened container rows store these pruned protos for args expansion and UI inspection. Risks/study: unexpected child union fields are silently ignored in `CloneWindowContainerChildProtoPruningChildren`, and cloning preserves raw fields generically without schema-aware validation beyond pruning.
