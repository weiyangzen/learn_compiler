# Research: sources/perfetto/ui/src/base/shared_disposable_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/shared_disposable_unittest.ts`
Purpose: confirms reference counting and misuse checks for shared async disposables. Important coverage: underlying dispose fires only at refcount zero, `isDisposed` visibility, and exceptions on double-dispose/clone-after-dispose. Study note: tests model exact disposal ordering expectations.
