# Research: sources/perfetto/protos/perfetto/trace/android/graphics/rect.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/graphics/rect.proto`
Purpose: reusable integer rectangle struct. Key symbols: `RectProto {left,top,right,bottom}`. Dependencies: self-contained. Integration role: one of the most reused geometry building blocks across Android/Winscope protos. Risks/study: no invariant enforcement (`left <= right`, etc.) in schema.
