# Research: sources/perfetto/ui/src/components/tracks/buffered_bounds.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/buffered_bounds.ts`
- Purpose: caches an expanded/quantized fetch window around the visible timeline span so panning does not force constant refetches.
- Important symbols: `BufferedBounds.update()`, `bounds` getter, `reset()`.
- Dependencies/integration: uses `TimeSpan.pad(...)` and bigint quantization helpers.
- Risks/study notes: the comment requires power-of-two `resolution`, but the class does not enforce that; update padding is one visible-duration on each side, so fetched span is 3x visible width.
