# Research: sources/perfetto/protos/perfetto/trace/android/windowmanager.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/windowmanager.proto`
Purpose: legacy/full-file wrapper for WM trace entries. Key symbols: `WindowManagerTraceFileProto` with first-field magic number and realtime offset, plus repeated `WindowManagerTraceEntry` carrying `elapsed_realtime_nanos`, `where`, and `WindowManagerServiceDumpProto`. Dependencies: imports `server/windowmanagerservice.proto`. Integration role: container format for full WM trace files, complementary to extension-based packets and patches. Risks/study: file autodetection depends on magic-number placement; timestamps are elapsed realtime, not generic trace clock.
