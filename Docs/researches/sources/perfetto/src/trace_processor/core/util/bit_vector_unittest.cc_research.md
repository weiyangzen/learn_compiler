# Research: sources/perfetto/src/trace_processor/core/util/bit_vector_unittest.cc

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/util/bit_vector_unittest.cc`
Purpose: broad behavioral tests for `BitVector`. Coverage includes construction, push/set/clear/change, word-boundary behavior, `count_set_bits_until_in_word`, `PackLeft`, prefix popcount, resize semantics, and especially `Compact` across empty/single-word/cross-word/spillover/non-aligned cases.

Dependencies: `bit_vector.h` and gtest/gmock. Integration role: regression protection for a performance-critical primitive whose correctness underpins null handling and filtering elsewhere. Risks: tests are value-oriented but do not cover performance-sensitive SIMD/x64 paths separately; comments still make boundary assumptions explicit. Study notes: helper conversions `BvFromStr`/`BvToStr` make the `Compact` semantics easy to reason about.
