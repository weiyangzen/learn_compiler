# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_ll_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_ll_abi.h`
Low-level track-event ABI for manual packet serialization. It exposes iterators over enabled data-source instances, dynamic-category checks, track interning helpers, and incremental-state queries like `PerfettoTeLlImplTrackSeen`. This is more flexible than the HL API but places far more correctness burden on the caller.
