# Research: sources/perfetto/ui/src/base/static_initializers.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/static_initializers.ts`
Purpose: one-time module-side initialization for libraries that need global configuration before broad use. Important symbols: `initializeImmer()` enabling patches/map-set and `setAutoFreeze(true)`, `initializeProtobuf()` disabling `Long.js` support, and guarded `initialize()`. Dependencies/integration: must be first import in bundle entrypoints; BigTrace entry does this explicitly. Risks/study notes: the guard throws if initialization is attempted twice outside normal module semantics; comments indicate auto-freeze is intentionally enabled despite historical bugs.
