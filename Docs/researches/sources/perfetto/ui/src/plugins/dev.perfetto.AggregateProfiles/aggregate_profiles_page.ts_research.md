# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/aggregate_profiles_page.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/aggregate_profiles_page.ts`
- Purpose: page component for browsing aggregate profiles as flamegraphs, with profile selection and dismissible explanations.
- Important symbols: `AggregateProfilesPage` keeps local `profiles`, `monitor`, `flamegraphMetrics`, and `currentTab`; `createFlamegraph` chooses flamegraph state for the selected profile; explanation visibility is persisted in `localStorage` under two keys.
- Dependencies/integration: consumes `Trace`, `AggregateProfile`, page state from `types.ts`, and shared widgets like `FlamegraphPanel`, `TabStrip`, `Callout`, `EmptyState`, `Stack`, `Select`, `Button`.
- Behavior: when `profiles` prop changes, the component resets `selectedProfileId`/`flamegraphState` via `onStateChange`; only the flamegraph tab is implemented, though the tab strip suggests planned future views.
- Risks: CSS class names used here are `pf-aggregate-profiles-page__*`, but the stylesheet in this group uses `.pf-pprof-page__*`, so styling likely does not apply; `currentTab` is local and not persisted; direct `localStorage` use assumes browser environment.
- Study notes: the page is mostly a UI wrapper around precomputed profile metrics supplied by the plugin entrypoint.
