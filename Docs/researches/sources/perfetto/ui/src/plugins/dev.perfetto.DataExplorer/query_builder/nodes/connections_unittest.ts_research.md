# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/connections_unittest.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/connections_unittest.ts`
- Purpose: large regression suite for graph wiring utilities around `addConnection`, `removeConnection`, `insertNodeBetween`, `reconnectParentsToChildren`, layout undocking, and secondary-input helpers.
- Important coverage: multi-input `IntervalIntersectNode`, mixed primary/secondary nodes like `AddColumnsNode` and `FilterDuringNode`, downstream propagation via `notifyNextNodes`, deletion/reconnection semantics, root-node/layout promotion, and helper APIs like `getSecondaryInput` / `validateSecondaryInputs`.
- Dependencies: exercises concrete node classes plus `graph_utils` behaviors; uses test factories from `../testing/test_utils`, `PerfettoSqlTypes`, and `singleNodeOperation` to simulate graph/render rules.
- Integration role: this file effectively documents expected Data Explorer graph semantics, especially around preserving port indices, not reconnecting secondary providers during deletion/removal, and keeping docked-node rendering consistent after topology changes.
- Risks surfaced by tests: connection logic is stateful and easy to regress around duplicate edges, primary-input overwrites, stale downstream column state, invisible docked children after undocking/reparenting, and incorrect promotion of secondary-input providers to roots.
- Study notes: the tests reveal several intended invariants not obvious from node code alone: only primary parents propagate through deletion, secondary-port identity must survive insertion/reconnection, and layout transfer is part of correctness, not just UI polish.
