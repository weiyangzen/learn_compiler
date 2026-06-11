# Research: sources/perfetto/ui/src/base/store.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/store.ts`
Purpose: immutable store abstraction with root stores and path-based sub-stores built on Immer. Important symbols: `createStore`, `Store<T>`, `RootStore`, `SubStore`, `edit`, `createSubStore`, `Migrate`, and path helpers from `object_utils`. Dependencies/integration: sub-stores proxy reads/writes through parent stores and use migration functions to tolerate missing/unknown subtrees. Risks/study notes: sub-store writes swallow only `TypeError` from missing parent paths and merely `console.warn`; `state` cache invalidation compares subtree references from parent state, so migration quality affects reference stability.
