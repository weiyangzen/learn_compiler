# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_actions.ts

Source group: `group-007590-18066662f054`
Grouped report: `Docs/researches/groups/group-007590-18066662f054_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_actions.ts`
- Purpose: small adapter layer that attaches UI-facing `NodeActions` callbacks to a `QueryNode`.
- Important symbols/configuration: `NodeActionHandlers` defines the host-owned callbacks; `createNodeActions` binds a concrete node; `createDeferredNodeActions` defers binding until `nodeRef.current` exists; `ensureAllNodeActions` lazily initializes action sets.
- Dependencies: only `QueryNode` and `NodeActions` from `query_node`.
- Integration role: decouples node instances from graph-controller operations like “add and connect table” or “insert modify/counter-to-intervals node at port”. This is the bridge from node UI affordances to higher-level CRUD handlers.
- Risks: action coverage is hard-coded to three callbacks, so adding new node-level actions requires edits in both concrete and deferred factories. `ensureAllNodeActions` trusts `initializedNodes`; if that set gets out of sync, nodes can be skipped permanently even if `context.actions` is missing.
- Study notes: this file is intentionally thin. The main design choice is deferred binding, which lets nodes be created before their final identity/placement is settled.
