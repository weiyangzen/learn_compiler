# Research: sources/perfetto/src/trace_processor/sqlite/module_state_manager.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/module_state_manager.h`
- Purpose: declares a shared/per-connection state manager for SQLite virtual table modules. It separates per-connection active/savepoint state from committed cross-connection state stored in `CommittedStateManager`.
- Important symbols: `ModuleStateManagerBase`, nested `PerVtabState`, `OnCreate`, `OnConnect`, `OnDestroy`, transaction/savepoint hooks, `GetStateByName`, and templated `ModuleStateManager<Module>` which type-erases `Module::State` into `void`.
- Dependencies: `base::FlatHashMap` for name lookup and `CommittedStateManager` for committed state sharing across connections/databases.
- Integration role: intended to be embedded in module context objects and called from SQLite module lifecycle callbacks (`Create`, `Connect`, `Destroy`, savepoint hooks). `PerVtabState*` is stored in each vtab instance.
- Risks: correctness depends on strict pairing with SQLite lifecycle callbacks and on `CommittedStateManager` outliving managers. The interface is type-erased, so mismatched `Module::State` use would be a hard cast bug.
- Study notes: this header documents the contract well, but implementation details for commit/rollback semantics live elsewhere; the key design point is “local mutable state + shared committed snapshot”.
