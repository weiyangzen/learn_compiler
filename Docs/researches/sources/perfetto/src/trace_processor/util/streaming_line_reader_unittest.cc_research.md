# Research: sources/perfetto/src/trace_processor/util/streaming_line_reader_unittest.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/streaming_line_reader_unittest.cc`
Purpose: validates both whole-input and incremental line tokenization behavior.

Important symbols/configuration: `LineSink` converts callback `StringView`s into owned `std::string`s for assertions. Tests cover empty-line preservation, chunk-boundary recombination, oversized write reservations, and randomized chunking over a 10k-character corpus.

Dependencies/integration: uses `base::SprintfTrunc`, Windows `ssize_t` typedef include, and `ElementsAreArray` matchers.

Risks/study notes: randomized test forces final newline, so it does not exercise the documented “unterminated last line is not emitted” behavior. The tests assume callback order exactly matches input order.
