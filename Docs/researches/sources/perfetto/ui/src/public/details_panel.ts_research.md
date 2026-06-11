# Research: sources/perfetto/ui/src/public/details_panel.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/details_panel.ts`
- Purpose: public contracts for generic details panels and track-event-specific detail panels, including optional permalink serialization.
- Important symbols: `DetailsPanel`, `TrackEventDetailsPanel`, `TrackEventDetailsPanelSerializeArgs`.
- Integration role: lets tracks expose event-specific UI while the core controls load scheduling, tab switching, and optional state serialization.
- Risk/study note: serialization state must be plain JS and mutable between construction and first `load()`, which is subtle but explicitly documented.
