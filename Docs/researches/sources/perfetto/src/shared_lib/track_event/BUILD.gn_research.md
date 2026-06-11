# Research: sources/perfetto/src/shared_lib/track_event/BUILD.gn

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/track_event/BUILD.gn`
Purpose: build graph for the shared-lib track-event implementation, split into `intern_map`, `track_event`, and an `intern_map` unittest target. Important config is `PERFETTO_SHLIB_SDK_IMPLEMENTATION` on the main source set plus deps on public headers, protozero, base, and tracing client API; integration role is packaging the C track-event backend separately from core shared-lib code; study note: only `intern_map` has direct unit-test coverage in this subset.
