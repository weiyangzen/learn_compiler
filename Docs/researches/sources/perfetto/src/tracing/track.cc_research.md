# Research: sources/perfetto/src/tracing/track.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/track.cc`
Implements track descriptor serialization and the `TrackRegistry`. Important symbols are `Track`, `ProcessTrack`, `ThreadTrack`, `NamedTrack`, `CounterTrack`, and `internal::TrackRegistry`; dependencies include procfs, thread naming, FNV hashing, UUID generation, and pbzero/gen descriptors. Major risks are OS-specific metadata collection (`/proc/self/*`), process-UUID stability assumptions, and registry state being global and mutex-protected.
