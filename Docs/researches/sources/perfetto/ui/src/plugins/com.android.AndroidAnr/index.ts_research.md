# Research: sources/perfetto/ui/src/plugins/com.android.AndroidAnr/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidAnr/index.ts`
- Purpose: plugin that exposes `android_anrs` as a slice track and optionally auto-selects/navigates to an ANR based on route args.
- Key symbols/config: `AndroidAnr.id`, `dependencies = [ProcessThreadGroupsPlugin]`, `ANR_TRACK_URI`, route-arg parser `getAnrArgsFromRouteArgs()`, `selectAnr()`, `pinAnrTrack()`.
- Dependencies/integration: includes Perfetto SQL modules `android.anrs` and `android.process_metadata`, registers `SliceTrack` via `SourceDataset`, creates workspace `TrackNode`, uses details panel/navigation helpers.
- Risks/study notes: module-global `anrArgs` stores activation-time route args and is not instance-local; SQL filters interpolate route args directly; `onTraceReady` listener defers selection scroll until the workspace is ready.
