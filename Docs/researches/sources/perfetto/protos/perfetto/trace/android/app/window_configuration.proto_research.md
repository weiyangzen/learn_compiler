# Research: sources/perfetto/protos/perfetto/trace/android/app/window_configuration.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/app/window_configuration.proto`
Purpose: proto representation of Android `WindowConfiguration`. Key symbols: `WindowConfigurationProto` with bounds and typed `windowing_mode`/`activity_type`. Dependencies: imports `graphics/rect.proto` and `typedef.proto`. Integration role: reused in configuration, remote animation, and WM dumps to normalize window config state. Risks/study: integer fields are still plain `int32`; the `typedef` option only documents intended enum domains.
