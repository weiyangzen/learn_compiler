# Research: sources/perfetto/src/trace_processor/read_trace_integrationtest.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/read_trace_integrationtest.cc`
Purpose: integration-tests `DecompressTrace` against real trace fixtures. Important coverage checks outer gzip, inner compressed packets, double-gzip-style nesting, and rejection of non-protobuf input; helper utilities open test data and slurp bytes. Integration role is end-to-end validation around format detection and decompression. Risks/study: tests are skipped when zlib is disabled, so those paths rely on build configuration coverage.
