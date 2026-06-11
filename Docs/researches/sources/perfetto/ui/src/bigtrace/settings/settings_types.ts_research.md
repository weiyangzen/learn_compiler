# Research: sources/perfetto/ui/src/bigtrace/settings/settings_types.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/settings_types.ts`
Defines shared setting/domain types: `SettingCategory`, `EnumOption`, `SettingDescriptor`, `Setting`, and `SettingFilter`. These types are the contract between backend settings service, stores, widgets, and query runner. Risk is low; note that `category` on descriptors is `string | undefined`, wider than `SettingCategory`.
