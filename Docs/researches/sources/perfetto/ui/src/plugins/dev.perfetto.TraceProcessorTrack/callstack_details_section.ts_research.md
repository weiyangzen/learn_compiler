# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/callstack_details_section.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/callstack_details_section.ts`
- Purpose: reusable details-panel section that shows begin and end callstacks for selected slices using stack-profile tables.
- Important symbols: `CallstackDetailsSection`, `queryCallstack(sliceId, argKey)`, `renderFrames`.
- Dependencies: module `callstacks.stack_profile`, intrinsic table `__intrinsic_track_event_callstacks`, graph traversal helper `_graph_scan!`, UI `Section`/`Tree`.
- Integration role: plugged into thread-slice details panels for trace-processor slice tracks and track-event tracks.
- Risks: SQL assembles `sliceId` and chooses callsite column by string logic; both are internal but directly interpolated. Rendering is flat with `#index`, not a nested tree, so parent/child relationships are linearized by depth order only.
