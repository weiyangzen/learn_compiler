# Research: sources/perfetto/src/trace_processor/importers/perf/spe_record_parser.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/spe_record_parser.cc`
- Purpose: parses one already-delimited SPE record into a `spe_record_table` row and resolves instruction addresses to frames when possible.
- Key symbols: cached `ToString`/`ToStringId` helpers; `Parse` loops over packet stream, filling `inflight_row_`; packet readers populate instruction/data addresses, latencies, operation, data source, and thread context.
- Dependencies/integration: uses `MappingTracker`, `ProcessTracker`, `TraceStorage`, and dummy mappings for unresolved frames; inserted rows land in `tables::SpeRecordTable`.
- Risks/study notes: only EL0 and EL1 instruction addresses are symbolized; records without instruction address still insert partial rows; unresolved mappings fall back to a single `"spe_dummy"` mapping, which preserves row completeness but loses provenance.
