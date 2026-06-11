# Research: sources/perfetto/ui/src/bigtrace/settings/settings_storage.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/settings_storage.ts`
Generic local settings manager for BigTrace-local settings, currently including theme and endpoint backing storage. `LocalSettingsStorage` registers settings via `SettingImpl`, tracks initial values for `requiresReload`, and persists through `LocalStorage`; `settingsStorage` registers the `theme` enum defaulting to `light`. Risk is that reload detection is session-relative because `initialValues` are captured at registration time.
