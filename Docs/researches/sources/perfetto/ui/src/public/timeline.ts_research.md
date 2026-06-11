# Research: sources/perfetto/ui/src/public/timeline.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/timeline.ts`
- Purpose: public contract for viewport navigation, timestamp formatting, hover/highlight state, and timezone settings.
- Important symbols: `Timeline`, `TimestampFormat`, `DurationPrecision`, pan/zoom/panIntoView APIs, `visibleWindow`, hover/highlight fields.
- Integration role: primary imperative API for trace navigation and global timeline presentation.
- Risk/study note: this interface is broad and mixes navigation, hover state, and formatting state; consumers need discipline to avoid overcoupling.
