# Research: sources/perfetto/ui/src/components/related_events/related_events_overlay.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/related_events/related_events_overlay.ts`
- Purpose: `Overlay` adapter that renders related-event arrows over the timeline.
- Important symbols: `RelatedEventsOverlay`, constructor-injected `getConnections()` callback.
- Dependencies/integration: delegates all drawing to `ArrowVisualiser`.
- Risks/study notes: connection computation happens on every overlay render via callback; no caching is shown here.
