# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/styles.scss

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/styles.scss`
- Purpose: styles the multi-trace modal, status indicators, add-card, and full-modal override sizing.
- Important symbols/config: `.pf-multi-trace-modal__status` uses pseudo-elements for colored dots; `.pf-multi-trace-modal-override` removes normal modal max sizing.
- Dependencies/integration/risks: tightly coupled to modal markup; visual status relies on CSS class suffixes returned by `getStatusInfo()`.
