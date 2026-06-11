# Research: sources/perfetto/protos/perfetto/metrics/android/unsymbolized_frames.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/unsymbolized_frames.proto`
Purpose: reports stack frames that could not be symbolized. Key symbols: `UnsymbolizedFrames.Frame` with `module`, `build_id`, `address`, and Chromium-specific `google_lookup_id`. Dependencies/integration: exposed through `TraceMetrics.unsymbolized_frames`; conceptually parallel to Chrome’s unsymbolized-args schema. Risks/study notes: symbol lookup behavior depends on external systems and conventions not encoded here; address plus module/build IDs form the real identity, so partial population weakens usefulness.
