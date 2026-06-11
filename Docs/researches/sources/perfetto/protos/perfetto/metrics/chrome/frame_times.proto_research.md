# Research: sources/perfetto/protos/perfetto/metrics/chrome/frame_times.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/frame_times.proto`
Purpose: benchmark-style frame time outputs for Chrome. Key symbols: repeated `frame_time`, `exp_frame_time`, `avg_surface_fps`, and `exp_avg_surface_fps`, each annotated with custom `unit` field options. Dependencies/integration: imports `custom_options.proto`; exposed as extension `frame_times`. Risks/study notes: semantic meaning of “exp_” fields is implied, not structurally enforced; unit metadata is string-based, so consumers must interpret it consistently.
