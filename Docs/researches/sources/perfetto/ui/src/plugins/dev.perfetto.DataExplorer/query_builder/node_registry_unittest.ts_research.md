# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_registry_unittest.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_registry_unittest.ts`
- Purpose: verifies registry CRUD behavior, allowed-children resolution, connection checks, and validation errors.
- Important coverage: overwrite behavior, optional descriptor fields, tuple listing, defaults vs per-node overrides, unregistered child blocking, validation of broken references.
- Dependencies: `NodeRegistry`, types from registry module, `NodeType`, mock `QueryNode`.
- Integration role: guards the metadata/whitelist machinery that graph menus and connection checks rely on.
- Risks: tests use simplified mock nodes and do not exercise deserialize/post-deserialize hooks.
- Study notes: connection permission is only true if the child `NodeType` can be mapped back to a registered registry ID and that ID appears in allowed children.
