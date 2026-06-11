# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.TracklUtils/index.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.TracklUtils/index.ts`
- Purpose: plugin of timeline/track utility commands and keyboard-layout settings.
- Important symbols/config: plugin settings `dvorakMode` and `azertyMode`; many commands for drawer toggling, track finding/pinning/filtering/copying, note creation, and adjacent-event navigation; helpers for regex/prompt parsing and ancestor-preserving copy.
- Dependencies/integration: deeply tied to `TraceImpl` command registry, omnibox prompts, workspaces, selection APIs, SQL engine/query results, track datasets, and time conversion.
- Risks/study notes: command behavior is powerful and mutable. `getNameOrPathFromArgOrPrompt` has a likely typo in `getName` (`' name'`). Regex-based track matching skips recursion below matching headless nodes to avoid duplicate path matches; that behavior is intentional and documented inline.
