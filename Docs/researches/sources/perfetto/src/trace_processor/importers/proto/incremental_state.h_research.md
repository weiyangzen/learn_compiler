# Research: sources/perfetto/src/trace_processor/importers/proto/incremental_state.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/incremental_state.h`
- Purpose: defines the ownership model and template machinery for incremental per-sequence state and pluggable `CustomState` classes.
- Key symbols: `InternedMessageMap`, `CustomState`, `CustomStateTraits`, `CustomStateClasses`, `IncrementalState::LookupInternedMessage`, `GetCustomState`, `FindUniqueType`.
- Dependencies/integration: ties packet-sequence state to specific extension classes like `TrackEventSequenceState`, `ProfilePacketSequenceState`, `V8SequenceState`, etc.
- Risks/study notes: tuple membership is compile-time enforced and duplicate types are rejected via `static_assert`; custom states may optionally require one tracker argument through `CustomStateTraits`; comments explain the refactor away from mutable back-pointers.
