# Research: sources/perfetto/include/perfetto/protozero/gen_field_helpers.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/gen_field_helpers.h`
Helper surface for `.gen.cc` implementations, optimized for code size rather than hot-path speed. It provides string and packed-field deserialization, serializer wrappers, unknown-field preservation, `MessageSerializer`, and `EqualsField` indirection with many `extern template`s. Risk/study point: several functions rely on out-of-line definitions elsewhere, so link completeness matters.
