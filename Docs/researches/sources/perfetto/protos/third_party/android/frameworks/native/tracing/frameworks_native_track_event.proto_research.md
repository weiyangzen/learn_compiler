# Research: sources/perfetto/protos/third_party/android/frameworks/native/tracing/frameworks_native_track_event.proto

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/android/frameworks/native/tracing/frameworks_native_track_event.proto`
- Purpose: defines native Android tracing payloads, mainly SurfaceFlinger workload metadata plus a few historical string extensions.
- Important symbols: `AndroidSurfaceFlingerWorkload` with nested `Source`, `Summary`, `Timings` (`SfCpu`, `Hwc`, `Re`, `Skia`), and `Stats`; `AndroidFrameworksNativeTrackEvent` extension block.
- ABI/schema details: extends `TrackEvent` using historical IDs `2001-2003`, `2007`, with comments documenting the allowed ranges and that `2100` is next. The nested timing fields are stable numeric slots for workload breakdowns.
- Dependencies: only the core Perfetto TrackEvent proto is imported publicly.
- Integration role: captures graphics/composition pipeline work submitted by SurfaceFlinger, complementing the framework/base process and scheduler events.
- Risks: comments indicate some IDs predate the base/native split, so ownership history matters for compatibility. Timing fields are sparse and semantically layered; consumers must distinguish SF CPU, HWC, RenderEngine, and Skia timing buckets correctly.
- Study note: this file is much narrower than the framework/base proto and is effectively the owner of the `surfaceflinger_workload` extension field referenced there.
