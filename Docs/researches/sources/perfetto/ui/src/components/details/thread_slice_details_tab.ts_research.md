# Research: sources/perfetto/ui/src/components/details/thread_slice_details_tab.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/details/thread_slice_details_tab.ts`
- Purpose: full slice details panel for thread slices, combining core slice info, thread-state breakdown, flow relationships, arguments, inline duration distribution, and contextual actions.
- Important symbols: `ITEMS` context-menu registry, `ThreadSliceDetailsPanel`, `TrackEventDetailsPanelSection`, `renderPrecedingFlows()`, `renderFollowingFlows()`, `renderDistribution()`, scope picker, distribution gating via `distributionLoaded`.
- Dependencies/integration: loads slice data with `getSlice()`, thread-state breakdown with `breakDownIntervalByThreadState()`, uses `extensions.addLegacySqlTableTab()` / `extensions.addDebugSliceTrack()`, integrates `DistributionSummary`/`openDistributionTab()`, and consumes `TraceImpl.flows`.
- Risks/study notes: `load()` has no visible cancellation/race protection if selection changes mid-flight; the “whole trace” dataset is cached after first lookup and not recomputed; binder contextual action injects Perfetto modules and then constructs a debug slice track from a hard-coded SQL union.
