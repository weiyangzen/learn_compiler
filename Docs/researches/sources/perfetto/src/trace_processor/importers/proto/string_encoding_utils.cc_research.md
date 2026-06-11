# Research: sources/perfetto/src/trace_processor/importers/proto/string_encoding_utils.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/string_encoding_utils.cc`
Provides local encoding helpers for converting Latin-1 and UTF-16LE/BE byte streams into UTF-8 without depending on external codecs. Important implementation pieces are the manual `Utf8::Append` encoder and `Utf16Iterator` template that decodes code units, handles surrogate pairs, and substitutes invalid sequences with `U+FFFD`. Risks are limited but clear: no BOM stripping, no charset auto-detection, replacement rather than error signaling for malformed UTF-16, and `PERFETTO_FATAL` only if internal code produces an impossible Unicode code point.
