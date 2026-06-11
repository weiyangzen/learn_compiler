# Research: sources/perfetto/ui/src/bigtrace/settings/settings_loader.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/settings_loader.ts`
Async orchestration layer that loads execution settings first, then metadata settings based on current filters. `SettingsLoader` tracks `loadingPhase`, load errors, deduplicates concurrent loads with `loadPromise`, and separates `loadSettings()` from `reloadMetadataSettings()`. Integration keeps the main store synchronous/testable; risks are global service dependency and partial-store states during phase transitions.
