# Research: sources/perfetto/protos/perfetto/trace/android/shell_transition.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/shell_transition.proto`
Purpose: structured shell transition lifecycle tracing. Key symbols: `ShellTransition` with many elapsed-realtime nanosecond timestamps, transaction IDs, handler/type/flags, repeated `Change`, and mapping messages `ShellHandlerMappings`/`ShellHandlerMapping`. Dependencies: imports `graphics/rect.proto`. Integration role: feeds animation/transition debugging and correlates WM-side and shell-side milestones. Risks/study: many timestamps are optional and represent different abort/merge paths; consumers must not assume a linear lifecycle.
