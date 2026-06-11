# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.FlagsPage/flags_page.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.FlagsPage/flags_page.ts`
- Purpose: settings-style UI for experimental feature flags and release-channel selection.
- Important symbols/config: `FlagsPage` filters non-plugin flags, fuzzy-searches by name, shows reload-required state via `channelChanged()`, and renders each flag through `FlagWidget` using `OverrideState`; special `releaseChannel` card is wired to `getNextChannel()` / `setChannel()`.
- Dependencies/integration/risks: depends on `featureFlags`, channel helpers, many shared widgets, and `GateDetector` for autofocus. Risks: search only indexes flag names; filter text is component-local and not route-synced; resetting flags does not itself reload unless the user uses the reload button.
