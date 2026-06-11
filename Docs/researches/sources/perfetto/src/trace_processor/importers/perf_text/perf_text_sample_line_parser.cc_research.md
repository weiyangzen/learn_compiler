# Research: sources/perfetto/src/trace_processor/importers/perf_text/perf_text_sample_line_parser.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_sample_line_parser.cc`
- Purpose: parses the first line of a `perf script`/`simpleperf` text sample and detects whether an input looks like perf text format.
- Key symbols: `FindTsAtEnd` heuristically finds `seconds.microseconds` at end of metadata prefix; `ParseSampleLine` extracts `comm`, optional `[cpu]`, `pid/tid` or `tid`, and converts timestamp to ns.
- Dependencies/integration: uses base string utilities only; tokenizer relies on this for both detection and sample header parsing.
- Risks/study notes: parsing is heuristic and format-sensitive; configurable perf script output may still break assumptions; tabs are normalized to double spaces to smooth perf vs simpleperf differences.
