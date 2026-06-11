# Research: sources/perfetto/ui/src/core/settings_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/settings_manager.ts`
- Purpose: typed settings registry backed by generic storage with zod validation, caching, reload detection, and immutable returned values.
- Important symbols/config: `PERFETTO_SETTINGS_STORAGE_KEY`, `SettingImpl`, `SettingsManagerImpl`, `deepFreeze`, `isReloadRequired`, `resetAll`.
- Dependencies/integration: depends on `zod` types and the abstract `Storage` interface; plugins register settings through proxies from app/trace/plugin manager layers.
- Risks/study notes: `load()` validates only already-registered settings, but constructor calls it before any registration, so invalid stored values are effectively normalized lazily in `SettingImpl.get()` rather than eagerly persisted. `getAllSettings()` sorts by `name`, while the test description says “sorted by id”. Equality/default/reload checks use `JSON.stringify`, so property order matters for object values.
