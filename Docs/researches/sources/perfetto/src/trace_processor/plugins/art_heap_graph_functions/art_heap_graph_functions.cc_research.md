# Research: sources/perfetto/src/trace_processor/plugins/art_heap_graph_functions/art_heap_graph_functions.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/art_heap_graph_functions/art_heap_graph_functions.cc`
Defines two intrinsic functions over HPROF primitive-array blobs: raw bytes passthrough and JSON decoding. Key logic is `ElementSize`, bounds checking against `element_count * elem_size`, `__intrinsic_heap_graph_array` returning `StaticBytes`, and `__intrinsic_heap_graph_array_json` decoding primitive arrays with `memcpy`; notably `long` values are stringified to preserve JSON precision. Risks include silent NULL on invalid blob ids/shape, host-endian/native-format assumptions, and no explicit handling for unsupported element types beyond emitting an empty JSON array body.
