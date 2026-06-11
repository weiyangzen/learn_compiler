# Research: sources/perfetto/ui/src/components/widgets/track_event_ref.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/track_event_ref.ts`
- Purpose: generic clickable reference widget for selecting any track event by table and numeric ID.
- Important symbols: `TrackEventRefAttrs` and `TrackEventRef` class.
- Dependencies/integration: thin wrapper over `trace.selection.selectSqlEvent`, `Anchor`, and `Icons.UpdateSelection`; generalizes patterns used by slice/thread-state references.
- Risks/study notes: `id` is typed as `number`, unlike some other SQL IDs that use branded types/bigints elsewhere.
