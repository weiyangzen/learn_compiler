# Research: sources/perfetto/src/trace_processor/importers/proto/string_encoding_utils_unittests.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/string_encoding_utils_unittests.cc`
Tests conversion coverage across the full Latin-1 page, a broad UTF-16 code-point range that forces 1-4 byte UTF-8 output and surrogate-pair paths, and malformed UTF-16 inputs that should yield repeated replacement characters. The fixtures use fixed byte arrays, so expected encodings are ABI-like and useful when auditing future changes. There is no BOM-focused coverage, which matches the implementation’s stated non-goal.
