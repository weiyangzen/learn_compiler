# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_actions_unittest.ts

Source group: `group-007590-18066662f054`
Grouped report: `Docs/researches/groups/group-007590-18066662f054_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_actions_unittest.ts`
- Purpose: focused tests for the delegation and initialization behavior in `node_actions.ts`.
- Important symbols/configuration: uses `createMockNode` from test utilities and tracks handler invocations in arrays rather than mocking frameworks.
- Dependencies exercised: `createNodeActions`, `createDeferredNodeActions`, `ensureAllNodeActions`, and the `NodeActionHandlers` contract.
- Integration role: locks down the exact descriptor keys used for inserts (`modify_columns`, `counter_to_intervals`) and verifies that deferred actions are safe no-ops before node creation.
- Key behaviors under test: correct argument forwarding, deferred activation once `nodeRef.current` is set, preserving preexisting `context.actions`, skipping already-initialized nodes, and creating actions that remain callable after initialization.
- Risks: entirely mock-based; it proves adapter behavior but not compatibility with real node classes or the surrounding graph state machinery.
