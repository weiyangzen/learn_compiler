# Research: sources/perfetto/src/trace_processor/importers/perf_text/perf_text_sample_line_parser.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_sample_line_parser.h`
- Purpose: declares parsed `SampleLine` shape and helpers for line parsing / format sniffing.
- Key API: `ParseSampleLine(std::string_view)` and `IsPerfTextFormatTrace(const uint8_t*, size_t)`.
- Integration role: boundary between raw text scanning and higher-level tokenization.
- Study notes: timestamp is already normalized to `int64_t` ns here, so downstream code stays clock-focused rather than string-focused.
