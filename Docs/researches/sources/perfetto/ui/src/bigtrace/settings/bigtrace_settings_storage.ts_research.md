# Research: sources/perfetto/ui/src/bigtrace/settings/bigtrace_settings_storage.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/bigtrace_settings_storage.ts`
Concrete store for backend settings plus loader delegation. `BigTraceSettingsStoreImpl` manages `SettingImpl` instances, persisted values, disabled-state storage, `buildSettingFilters()`, and reload detection by snapshotting `TRACE_ADDRESS` filters; it exposes loader-derived flags such as `isExecConfigLoading` and `metadataLoadError`. Integration-wise it is the main state backing query execution and settings UI; risks are stringifying filters for equality and using categories/options to sanitize outgoing values.
