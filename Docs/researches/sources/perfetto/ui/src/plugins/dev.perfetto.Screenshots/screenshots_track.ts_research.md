# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/screenshots_track.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/screenshots_track.ts`
- Purpose: constructs a `SliceTrack` view over screenshots, with custom tooltip expansion behavior and screenshot details panel.
- Important symbols: local `imageSlot: QuerySlot<string>` caches tooltip image fetches; dataset query synthesizes `name`, forces `dur = -1` and `depth = 0` so screenshot instants render as fading spans; tooltip lazily fetches `screenshot.jpg_image`.
- Dependencies: `SliceTrack`, `SourceDataset`, `materialColorScheme`, query decoders `LONG/NUM/STR`, `ScreenshotDetailsPanel`.
- Integration role: renderer factory called by the plugin entrypoint for `/screenshots`.
- Risks: same JPEG-vs-PNG MIME mismatch as details panel. Tooltip issues a separate query per hovered screenshot, mitigated only by `QuerySlot` keyed on `id`.
