# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/wattson_thread_utils.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/wattson_thread_utils.ts`
- Purpose: utility to create and place a per-thread Wattson power counter track, optionally pinned and/or scrolled into view.
- Important symbols: `addWattsonThreadTrack`, generated URI `dev.perfetto.Sched#WattsonThreadCounter_${utid}`, `WATTSON_THREAD_TRACK_KIND`, and gap-filling SQL via `LEAD(...)`.
- Dependencies: `CounterTrack`, `Trace`, `TrackNode`, `THREAD_STATE_TRACK_KIND`, and Wattson task-attribution modules.
- Integration role: called from thread aggregation “Show” buttons and from plugin startup pinning logic to add focused power tracks into the workspace near the corresponding thread track.
- Risks: SQL interpolates `utid` directly; values are numeric/internal. Placement logic depends on finding an existing thread-state track by tag, otherwise it falls back to a generic name/location.
