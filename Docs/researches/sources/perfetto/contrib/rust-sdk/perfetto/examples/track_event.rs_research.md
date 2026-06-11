# Research: sources/perfetto/contrib/rust-sdk/perfetto/examples/track_event.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/examples/track_event.rs`
Feature tour for track-event APIs. It covers category callbacks, registered named/counter tracks, flows, explicit timestamps, named tracks, raw proto field injection, proto-defined tracks, integer/double counters, and repeated emission in a loop after backend/category initialization. Risks are mostly instructional: infinite loop, system-backend dependency, and a wide API surface that depends on correct category registration and track identity management.
