# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/screenshot_panel.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/screenshot_panel.ts`
- Purpose: details panel that loads base64 screenshot bytes for a selected screenshot slice and renders the image.
- Important symbols: `ScreenshotDetailsPanel` implements `TrackEventDetailsPanel`; `load(selection)` queries `slice` by `id` and extracts `screenshot.jpg_image`; `render()` shows loading text until `imageData` exists.
- Dependencies: Mithril, `Engine`, `TrackEventSelection`, `exists`, `STR`.
- Integration role: used by screenshot track details-panel factory for per-event drilldown.
- Risks: SQL is string-interpolated with `selection.eventId`; likely numeric-only here, but still direct interpolation. Rendered MIME is `image/png` while SQL arg key is `jpg_image`; if payload is really JPEG, browser leniency is relied on.
