# Research: sources/perfetto/ui/src/bigtrace/layout/omnibox.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/bigtrace/layout/omnibox.ts`
Purpose: BigTrace omnibox UI and presentational dropdown layer, mirroring the main app’s omnibox with BigTrace-specific behavior. Important symbols: `Omnibox`, mode-specific renderers, recent-command tracking, `OmniboxWidget`, `OmniboxOptionRow`, and `fuzzyFilterCommands()`. Dependencies/integration: heavily tied to `BigTraceApp.instance.omnibox/commands`, Mithril, fuzzy matching, popup/chip/hotkey widgets, and registered omnibox modes. Risks/study notes: search-mode submit is intentionally a no-op in BigTrace; outside-click handling is manually wired; command palette excludes its own opener command to avoid recursive no-op clutter.
