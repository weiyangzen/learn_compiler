# Research: sources/perfetto/protos/perfetto/trace/android/view/insetssource.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/insetssource.proto`
Purpose: proto form of an individual `InsetsSource`. Key symbols: frame/visible frame, visible flag, `type_number`, attached insets, deprecated string `type`. Dependencies: imports insets and rect protos. Integration role: reused in both client and WM-side insets state. Risks/study: old string type and new numeric type coexist; consumers should prefer `type_number`.
