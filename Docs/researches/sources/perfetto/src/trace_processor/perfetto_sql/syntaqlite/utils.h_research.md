# Research: sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/utils.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/utils.h`
Tiny C++ helper that converts a `SyntaqliteTextSpan` to authored source text via `syntaqlite_parser_span_text`, returning `std::string_view` without allocation. Dependency is only the amalgamated header; integration role is to normalize span access back to call-site text instead of macro-expanded text. Risk is lifetime: returned view aliases parser-owned/current input memory and becomes invalid after parser advance/reset/destroy.
