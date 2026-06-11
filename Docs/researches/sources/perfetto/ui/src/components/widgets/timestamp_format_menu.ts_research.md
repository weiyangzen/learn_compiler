# Research: sources/perfetto/ui/src/components/widgets/timestamp_format_menu.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/timestamp_format_menu.ts`
- Purpose: submenu for choosing global timestamp display format and custom timezone override.
- Important symbols: `TimestampFormatMenuItem`, local `renderMenuItem`, `formatTimezone`, `timezoneOffsetMap`, and nested `Custom` submenu.
- Dependencies/integration: mutates `trace.timeline.timestampFormat` and `timeline.timezoneOverride`.
- Risks/study notes: custom timezone list iterates all keys in `timezoneOffsetMap`, which may be large; changing format writes directly to mutable timeline state without any visible redraw trigger here.
