# Research: sources/perfetto/ui/src/bigtrace/settings/endpoint_storage.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/endpoint_storage.ts`
Registers the local BigTrace endpoint setting in `LocalSettingsStorage`. It uses the shared `BIGTRACE_SETTINGS_STORAGE_KEY`, Zod `string()`, default endpoint `https://brush-googleapis.corp.google.com/v1`, and marks the setting `requiresReload`. Main note: endpoint storage shares the same underlying local-storage namespace as other BigTrace settings.
