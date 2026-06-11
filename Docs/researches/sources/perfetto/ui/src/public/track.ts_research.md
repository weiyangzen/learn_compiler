# Research: sources/perfetto/ui/src/public/track.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/track.ts`
- Purpose: main public track/rendering API, covering registration, renderer lifecycle, event details, settings, overlays, and tagging.
- Important symbols: `TrackManager`, `Track`, `TrackRenderer`, `TrackTags`, `TrackRenderContext`, `TrackMouseEvent`, `Overlay`, `TrackSetting`.
- Integration role: foundational contract for all timeline tracks and cross-track systems such as selection, flows, filtering, and overlays.
- Risks: very broad API with many optional hooks. `TrackTags` is partly structured and partly open-ended, which is flexible but weakly typed. Several legacy comments indicate ongoing refactoring.
