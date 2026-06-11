# Research: sources/perfetto/protos/perfetto/trace/android/viewcapture.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/viewcapture.proto`
Purpose: compact captured view tree for Winscope. Key symbols: `ViewCapture` with interned package/window name IDs and repeated `View` nodes carrying geometry, transforms, text/content-description IIDs, and parent relationships. Dependencies: self-contained. Integration role: serializes a UI tree snapshot without duplicating repeated strings. Risks/study: decoding requires external string interning context not visible here; tree integrity depends on IDs/parent IDs rather than nesting.
