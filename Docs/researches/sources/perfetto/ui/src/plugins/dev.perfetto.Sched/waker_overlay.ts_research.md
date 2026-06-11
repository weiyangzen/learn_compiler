# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/waker_overlay.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/waker_overlay.ts`
- Purpose: overlay for selected CPU-slice events that visualizes wakeup latency, wakeup timestamp, and waker CPU position.
- Important symbols: `WakerOverlay` implements `Overlay`; `wakeupSlot: QuerySlot<SchedWakeupInfo | undefined>` caches async wakeup lookups; `cpuSliceTrackSelected` gates rendering to `track_event` selections whose `trackUri` starts with `CPU_SLICE_URI_PREFIX`.
- Dependencies: sched SQL helpers `getSched`, `getSchedWakeupInfo`, track URI helper `uriForSchedTrack`, drawing helpers `drawVerticalLineAtTime`, `drawDoubleHeadedArrow`, `canvasSave`, `Duration.humanise`.
- Integration role: reads `trace.selection.selection`, resolves wakeup metadata for the selected sched slice, then draws on top of timeline/cpu tracks using current `renderedTracks`.
- Risks: all drawing depends on matching `track.node.uri` values in `renderedTracks`; missing track bounds silently suppress marker/arrow. Latency text only appears when measured width fits; narrow selections may hide useful data.
