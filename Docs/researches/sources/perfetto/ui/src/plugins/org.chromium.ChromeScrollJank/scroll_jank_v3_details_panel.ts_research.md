# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_v3_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_jank_v3_details_panel.ts`
- Purpose: details panel for `chrome_janky_frame_presentation_intervals`, with links back to EventLatency and cause/subcause stages.
- Important symbols: `Data`, `load()`, `loadJankyFrames()`, `loadSlices()`, `hasCause()`, `hasSubcause()`, and `getLinksSection()`.
- Dependencies/integration: queries jank interval tables, raw `slice`, and uses `renderSliceRef` to jump to the plugin EventLatency track.
- Risks/study notes: SQL uses double-quoted string literals in a few places, relying on SQLite permissiveness. Cause/subcause matching looks up descendant slices by exact name, so naming mismatches will silently drop links.
