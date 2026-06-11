# Research: sources/perfetto/ui/src/test/chrome_scroll_jank_plugin.test.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/test/chrome_scroll_jank_plugin.test.ts`
- Purpose: plugin-specific E2E tests for Chrome Scroll Jank tracks and details-panel navigation links.
- Important symbols: imported `EVENT_LATENCY_TRACK`, `SCROLL_TIMELINE_TRACK`, `SCROLL_TIMELINE_V4_TRACK`; helper `selectPluginSlice()` queries plugin tables directly then uses `trace.selection.selectTrackEvent`.
- Dependencies: enabled plugin `org.chromium.ChromeScrollJank`, trace fixture `chrome/scroll_m144.pftrace`, Playwright, in-page access to `self.app.trace`.
- Integration role: validates plugin-generated slices plus cross-entity navigation paths that omnibox search cannot reach.
- Risks: helper builds raw SQL with interpolated names/timestamps inside `page.evaluate`; test stability depends on exact fixture contents and plugin table schema.
