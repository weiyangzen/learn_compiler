# Research: sources/perfetto/ui/src/base/object_utils.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/object_utils.ts`
Purpose: loose object/tree helpers plus lightweight equality/type guards. Important symbols: `getPath()` returns nested values or `undefined`, `setPath()` mutates only the terminal node and throws if intermediate nodes are missing or path is empty, `shallowEquals()`, `isString()`, and `isEnumValue()`. Dependencies/integration: uses `assertExists` and `exists`; `store.ts` depends on path helpers for sub-store projection. Risks/study notes: `setPath()` does not auto-create intermediate objects despite the comment wording, and `shallowEquals()` is reference-based for nested values.
