# Research: sources/perfetto/protos/perfetto/trace/android/inputmethodeditor.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/inputmethodeditor.proto`
Purpose: top-level trace file formats for IME client/service/manager dumps. Key symbols: three per-entry messages, three file wrapper messages with required first-field magic numbers and `real_to_elapsed_time_offset_nanos`, and nested client-side grouping. Dependencies: imports many IME/view/server protos. Integration role: Winscope-readable trace container format for IME subsystem snapshots. Risks/study: magic-number-first-field requirement is ABI-relevant for autodetection; timestamps are elapsed realtime and need offset translation for wall-clock correlation.
