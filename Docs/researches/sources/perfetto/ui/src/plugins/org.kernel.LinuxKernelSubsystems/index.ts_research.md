# Research: sources/perfetto/ui/src/plugins/org.kernel.LinuxKernelSubsystems/index.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.LinuxKernelSubsystems/index.ts`
- Purpose: adds Linux-kernel subsystem visualizations, currently runtime power management (RPM) slice tracks.
- Important symbols: plugin id `org.kernel.LinuxKernelSubsystems`, dependency on `TraceProcessorTrackPlugin`, `addRpmTracks`, and summary node names `Linux Kernel` / `Runtime Power Management`.
- Dependencies: `createTraceProcessorSliceTrack`, `SLICE_TRACK_KIND`, `TrackNode`, trace-processor tables `track` and `_slice_track_summary`.
- Integration role: query-driven discovery of RPM tracks, converting trace-processor track ids into UI tracks plus workspace hierarchy.
- Risk/study note: URI names are derived from `deviceName`; odd characters or duplicate names may deserve validation.
