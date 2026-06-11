# Research: sources/perfetto/src/trace_processor/sqlite/module_state_manager.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/module_state_manager.cc`
Purpose: transaction/savepoint lifecycle logic for per-vtab state management.

Important symbols/configuration: `OnCommit` copies active states into `CommittedStateManager` or removes deleted tables; `OnRollback` restores committed state or drops uncommitted tables; `OnCreate` allocates/records a `PerVtabState`; `OnConnect` can cold-attach to state committed by another connection; `OnDestroy` resets active state; `OnSavepoint`, `OnRelease`, `OnRollbackTo` manage snapshot stacks; `GetState`/`GetStateByName` expose active state.

Dependencies/integration: depends on the unseen `module_state_manager.h` definitions and the shared committed-state store.

Risks/study notes: savepoint snapshots store shared pointers, so rollback is pointer-level restoration, not deep copy; cold attach behavior is important for multi-connection visibility.
