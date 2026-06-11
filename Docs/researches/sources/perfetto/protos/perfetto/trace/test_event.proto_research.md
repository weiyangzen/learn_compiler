# Research: sources/perfetto/protos/perfetto/trace/test_event.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/test_event.proto`
Purpose: dedicated testing-only trace payload. Important symbols: top-level `TestEvent`, nested recursive `TestPayload`, ProtoVM test messages (`ProtoVmMessage`, `ProtoVmPatch`, `ProtoVmIncrementalState`), and imported `DebugAnnotation` use. Integration role: wired into `TracePacket.for_testing`. Risks/study: this file intentionally exercises nested payloads, incremental merge semantics, and ProtoVM state handling rather than production behavior.
