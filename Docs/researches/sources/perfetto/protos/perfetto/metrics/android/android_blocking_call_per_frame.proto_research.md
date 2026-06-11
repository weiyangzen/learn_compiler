# Research: sources/perfetto/protos/perfetto/metrics/android/android_blocking_call_per_frame.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_call_per_frame.proto`
Per-frame analogue of `AndroidBlockingCall`, focused on max/mean duration and count per frame. Standalone schema, intended as a shared submessage for frame-oriented CUJ outputs. Same study caveat applies: duplicated ms/ns values require producers to keep conversions consistent.
