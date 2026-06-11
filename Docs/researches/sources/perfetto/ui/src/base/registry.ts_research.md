# Research: sources/perfetto/ui/src/base/registry.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/registry.ts`
Purpose: generic keyed registry with duplicate protection and disposable registrations. Important symbols: `Registry<T>`, `Registry.kindRegistry()`, `register()`, `get()/tryGet()/has()`, iteration support, and `RegistryError`. Dependencies/integration: relies on `Disposable`/`Symbol.dispose` semantics for unregister handles. Risks/study notes: `get()` throws on misses by design; `unregisterAllForTesting()` is explicitly test-oriented state reset.
