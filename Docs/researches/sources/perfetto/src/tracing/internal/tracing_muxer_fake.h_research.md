# Research: sources/perfetto/src/tracing/internal/tracing_muxer_fake.h

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/tracing_muxer_fake.h`
Purpose: declaration of the fail-fast fake muxer and its fake platform. It exposes `TracingMuxerFake::Get()` as the singleton accessor used before initialization.

Important symbols/config: nested `FakePlatform`, overrides mirroring the real muxer surface, and `PERFETTO_NO_DESTROY` singleton storage. Dependencies are `TracingMuxer` and compiler annotations.

Study notes: this header shows the design choice clearly: uninitialized tracing state is represented by a concrete object, not `nullptr`. That keeps calling code simpler and pushes misuse detection into a centralized implementation.
