# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_details_panel.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_details_panel.ts`
Purpose: details panel for a single `thread_state` row, including previous/next states, waker/wakee relationships, and a critical-path-lite action. Important symbols: `ThreadStateDetailsPanel`, `RelatedThreadStates`, `load()`, `renderTree()`, `renderRelatedThreadStates()`, and `isLoading()`. Dependencies/integration: uses shared SQL helpers for thread state/process/thread lookups, `ThreadStateRef` components, `goToSchedSlice` links, and optionally the exposed `CRITICAL_PATH_LITE_CMD`. Risks/study notes: multiple dependent async queries are run sequentially without cancellation; running slices derive waker info heuristically from the preceding runnable state when direct waker linkage is absent.
