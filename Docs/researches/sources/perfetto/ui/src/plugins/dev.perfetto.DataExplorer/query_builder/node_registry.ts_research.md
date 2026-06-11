# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_registry.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_registry.ts`
- Purpose: registry for node metadata, factories, deserializers, child-connection rules, and pre/post-deserialization hooks.
- Important symbols: `PreCreateContext`, `NodeFactoryContext`, `PreCreateState`, `NodeDescriptor`, `NodeRegistry`, singleton `nodeRegistry`.
- Dependencies: `QueryNode`, `NodeType`, `NodeContext`, `SqlModules`, `Trace`.
- Integration role: central catalog driving menus, creation, serialization lookup, connection validation, landing-page visibility, and deserialization lifecycle.
- Risks: registration silently overwrites existing IDs and `NodeType` mappings. Child-connection validity depends on registry IDs, not `NodeType` alone, so stale `allowedChildren` references must be validated separately.
- Study notes: `allowedChildren` has three modes: undefined uses registry default, empty array forbids children, non-empty array is explicit whitelist.
