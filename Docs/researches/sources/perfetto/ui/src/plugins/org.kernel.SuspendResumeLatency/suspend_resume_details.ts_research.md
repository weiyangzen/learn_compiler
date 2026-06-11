# Research: sources/perfetto/ui/src/plugins/org.kernel.SuspendResumeLatency/suspend_resume_details.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.SuspendResumeLatency/suspend_resume_details.ts`
- Purpose: detail panel for a selected suspend/resume slice, rendering extracted args plus a thread jump link.
- Important symbols: `SuspendResumeDetailsPanel`, `loadSuspendResumeEventDetails`, `goToThread`, `SuspendResumeEventDetails`.
- Dependencies: Mithril widgets (`DetailsShell`, `GridLayout`, `Tree`, `Timestamp`, `DurationWidget`, `Anchor`), trace `selection`, thread map, and trace-processor queries against `slice` and `thread_state`.
- Integration role: used as the `detailsPanel` factory in the latency track; it loads event metadata asynchronously then allows navigation to the covering `thread_state` row.
- Risks: the detail query filters `FROM slice WHERE slice_id = ${id}` while most code elsewhere uses `id`; this should be verified against schema. Missing thread-map entries render `null`, so some events may have no visible panel.
