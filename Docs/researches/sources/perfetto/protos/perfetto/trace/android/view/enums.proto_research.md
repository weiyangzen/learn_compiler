# Research: sources/perfetto/protos/perfetto/trace/android/view/enums.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/enums.proto`
Purpose: shared Android display and transition enums. Key symbols: `DisplayStateEnum`, `DisplayStateReason`, `TransitionTypeEnum`. Dependencies: self-contained. Integration role: reusable symbolic constants for display/power/WM transitions. Risks/study: contains negative value `TRANSIT_UNSET`, and not every consumer field in other protos is strongly typed to these enums.
