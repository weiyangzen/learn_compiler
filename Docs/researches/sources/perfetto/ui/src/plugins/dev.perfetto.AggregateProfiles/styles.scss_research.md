# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/styles.scss

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/styles.scss`
- Purpose: stylesheet intended for the Aggregate Profiles page.
- Important symbols/configuration: defines styles under `.pf-pprof-page` with sub-elements for explanations, tabs, help icon, controls, profile label/select, progress, and loading state.
- Dependencies/integration: imports shared theme variables from `../../assets/theme`.
- Risks: selector root `.pf-pprof-page` does not match the component’s emitted class `.pf-aggregate-profiles-page`, so these rules appear orphaned unless another page uses them.
- Study notes: this mismatch is the clearest maintenance issue in the Aggregate Profiles subset.
