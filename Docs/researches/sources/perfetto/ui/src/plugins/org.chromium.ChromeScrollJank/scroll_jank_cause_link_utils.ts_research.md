# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_cause_link_utils.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_cause_link_utils.ts`
- Purpose: resolves likely jank-cause threads/tracks and creates clickable links that focus the relevant area in the trace UI.
- Important symbols: `EventLatencyStage`, `EventLatencyCauseThreadTracks`, `getScrollJankCauseStage()`, `getEventLatencyCauseTracks()`, `getChromeCauseTracks()`, `getCauseLink()`.
- Dependencies/integration: depends on `ScrollJankCauseMap`, the stdlib helper module `chrome.scroll_jank.scroll_jank_cause_utils`, and trace selection/scroll APIs.
- Risks/study notes: returns human-readable error strings if track IDs cannot be mapped to registered track URIs. Thread grouping logic collects all track IDs per `utid`, which matters for multi-track selections.
