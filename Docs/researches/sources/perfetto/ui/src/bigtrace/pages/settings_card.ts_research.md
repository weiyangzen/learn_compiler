# Research: sources/perfetto/ui/src/bigtrace/pages/settings_card.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/settings_card.ts`
Reusable settings-card UI with optional enable/disable toggle and helper renderer for BigTrace backend settings. `BigTraceSettingsCard` composes `Card`, `Switch`, and style classes; `renderBigTraceSettingCard()` adds validation hints for empty enabled string/string-array filters and “unlimited” hints for number settings matching a description convention. Integration depends on `Setting` metadata and `renderSetting()`; risk is business logic partially encoded in description text regexes and UI heuristics.
