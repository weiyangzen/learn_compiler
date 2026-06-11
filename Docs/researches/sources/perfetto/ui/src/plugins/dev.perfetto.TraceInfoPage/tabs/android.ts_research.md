# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/android.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/android.ts`
- Purpose: loads and renders Android-specific trace metadata: package list, game interventions, aflags, and aflag import errors.
- Important symbols: `loadAndroidData`, `hasAndroidData`, `AndroidTab`; helpers `formatModeInterventions`, `formatCurrentMode`; section components for packages, interventions, aflags.
- Dependencies: Android tables `package_list`, `android_game_intervention_list`, module `android.aflags`, `_trace_import_logs`; UI widgets `Section`, `Grid`, `Callout`, `Select`, `FormGrid`.
- Integration role: optional trace-info tab shown only when any Android dataset or aflag error exists.
- Risks: `timestamps.sort()` on bigint array uses default lexical sort, not numeric comparator. `selectedTs` is initialized to first sorted timestamp only once; data refresh behavior is simple but not reactive beyond redraw.
