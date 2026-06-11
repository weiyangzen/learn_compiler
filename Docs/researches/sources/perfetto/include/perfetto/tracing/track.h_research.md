# Research: sources/perfetto/include/perfetto/tracing/track.h

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/include/perfetto/tracing/track.h`
Purpose: core public model for trace tracks, track descriptors, and track metadata registration.

- `Track` is the base value type with `uuid` and `parent_uuid`; default parent is the current process track, and UUIDs are mixed with process identity to reduce collisions.
- Important constructors/helpers: `Track::Global`, `Track::FromPointer`, `Track::ThreadScoped`, `CompileTimeHash`, `MakeProcessTrack`, `MakeThreadTrack`.
- Concrete track types: `ProcessTrack`, `ThreadTrack`, `NamedTrack`, `CounterTrack`; each adds serialization and metadata shaping for different trace concepts.
- `NamedTrack` supports sibling merge behavior via descriptor enums and optional string/integer merge keys.
- `CounterTrack` is a fluent immutable builder for counter metadata: unit, type, category, multiplier, incremental flag.
- Internal integration point: `internal::TrackRegistry` stores serialized descriptors keyed by UUID, exposes `InitializeInstance`, `UpdateTrack`, `EraseTrack`, and `SerializeTrack`.
- Dependencies span process/thread utilities, platform IDs, protozero/protobuf-generated descriptor types, FNV-1a hashing, and tracing internals.
- Risks/study notes: several APIs require stable/static lifetimes for names or unit strings; pointer-derived IDs are only safe with non-global parents or explicit termination discipline; `TrackRegistry` uses a global singleton and coarse mutex around a `std::map`, so correctness depends on initialization order and consistent UUID generation.
