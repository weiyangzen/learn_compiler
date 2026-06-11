# Research: sources/perfetto/src/tracing/internal/track_event_internal.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/internal/track_event_internal.cc`
- Purpose: internal implementation for Perfetto track events: category registration/filtering, observer fanout, timestamp/clock handling, incremental-state resets, packet construction, and event/debug-annotation writing.
- Important symbols:
  - `TrackEventSessionObserverRegistry`: global leaked registry of observers keyed by `TrackEventCategoryRegistry*`, guarded by `recursive_mutex`.
  - `NameMatchesPattern` / `NameMatchesPatternList`: simple matcher supporting exact names and a single trailing `*`.
  - `TrackEventInternal::Initialize(...)`: builds a `DataSourceDescriptor` named `"track_event"` with serialized available categories.
  - `EnableTracing` / `DisableTracing`: enable per-instance category bits across all known registries and notify observers.
  - `IsCategoryEnabled(...)`: filter policy implementing exact/pattern/wildcard matching over enabled/disabled categories and tags, with default disablement for `"slow"` and `"debug"` tags when no enabled tags are specified.
  - `ResetIncrementalState(...)`: emits packet defaults, optional `ClockSnapshot`, default-thread/process track descriptors, and optional thread-time counter-track descriptor.
  - `NewTracePacket(...)`: central timestamp encoding logic, especially incremental clock delta encoding.
  - `WriteEvent(...)`: populates packet/event type, thread-time sampling counters, and category interning.
- Dependencies:
  - Public track-event types/registries, data source config, interned-field helpers, pbzero proto writers for descriptors/packets/clocks/annotations/tracks, base time and CPU-time helpers, optional macOS signpost API.
- Integration role:
  - Provides the implementation behind the `"track_event"` data source registered with the muxer.
  - Relies on per-instance enable bits in `TrackEventCategoryRegistry` and on `TraceWriterBase`/incremental-state machinery from the tracing core.
  - Session observers offer extension points around setup/start/stop/incremental-clear.
- Risks:
  - Category matching semantics are subtle: disabled tags/categories can override enabled ones depending on match phase, and wildcard support is deliberately minimal.
  - `session_count_` increments on `OnStart` but this file does not show a decrement on stop; if that count is expected to mean “active sessions,” usage must be checked elsewhere.
  - Timestamp behavior depends on `default_clock`, `timestamp_unit_multiplier`, and prior incremental state; mistakes here would corrupt trace chronology/decoding.
- Study notes:
  - Start with `Initialize`, `EnableTracing`, and `IsCategoryEnabled` to understand configuration.
  - Then study `ResetIncrementalState` and `NewTracePacket` to understand emitted wire format and time encoding.
  - The macOS signpost block is a platform-specific clock-synchronization aid, not general trace content.
