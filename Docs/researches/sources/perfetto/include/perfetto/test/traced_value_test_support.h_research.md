# Research: sources/perfetto/include/perfetto/test/traced_value_test_support.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/test/traced_value_test_support.h`
Test-only helper for converting arbitrary `TracedValue`-serializable objects into a JSON-like debug string. Key API is template `TracedValueToString`, which serializes into a `pbzero::DebugAnnotation` via `WriteIntoTracedValue` and then calls exported `internal::DebugAnnotationToString`. Dependencies are traced-value APIs, protozero buffered messages, and the generated `debug_annotation.pbzero.h`; integration role is making failed tests easier to inspect, not providing stable semantic comparison. Risk/study note: the header explicitly warns the string format is unstable and unsuitable for equality assertions.
