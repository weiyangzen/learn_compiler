# Research: sources/perfetto/ui/src/bigtrace/settings/setting_impl.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/setting_impl.ts`
Unified implementation of the `Setting<T>` interface used by both local and backend settings stores. `SettingImpl` validates reads with Zod, persists writes via a generic `ValueStorage`, supports optional disabled-state storage, and triggers `m.redraw()` on all mutations. Risks: equality for `isDefault` is by reference/value `===`, and redraw-on-set makes it UI-framework coupled.
