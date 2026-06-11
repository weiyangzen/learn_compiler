# Research: sources/sysprof/src/libsysprof/sysprof-callgraph-frame-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph-frame-private.h`
- Purpose: private constructor for view objects that wrap internal `SysprofCallgraphNode` pointers.
- Important symbols/config: `_sysprof_callgraph_frame_new_for_node()` binds a node to a public `SysprofCallgraphFrame`.
- Dependencies/integration: used by `SysprofCallgraph`, descendants model, and frame child enumeration.
- Risks/study notes: node lifetime is external; frame objects depend on owning callgraph/model remaining alive.
