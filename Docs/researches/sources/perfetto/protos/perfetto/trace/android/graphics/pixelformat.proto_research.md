# Research: sources/perfetto/protos/perfetto/trace/android/graphics/pixelformat.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/graphics/pixelformat.proto`
Purpose: enum namespace for pixel formats. Key symbols: `PixelFormatProto.Format` with signed legacy constants and newer numeric formats. Dependencies: self-contained. Integration role: referenced by window layout params and likely other display-related protos. Risks/study: includes negative enum values; schema does not cover every Android pixel format.
