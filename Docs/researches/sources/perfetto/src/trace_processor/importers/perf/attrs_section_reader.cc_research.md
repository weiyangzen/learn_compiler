# Research: sources/perfetto/src/trace_processor/importers/perf/attrs_section_reader.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/attrs_section_reader.cc`
Purpose: implements iteration over the perf file’s attrs section. Important symbols: `AttrsSectionReader::Create` validates section sizing against `PerfFile::Header`, computes `num_attr` and per-entry `attr_size`, and `ReadNext` reads one `perf_event_attr` plus its `ids` section descriptor. Dependencies/integration: used by `PerfDataTokenizer::ParseAttrs`; depends on `PerfFile`, `Reader`, `TraceBlobView`, and status helpers. Risks/study notes: structural validation is good, but `ReadNext` uses `PERFETTO_CHECK` for actual reads, so certain truncated/corrupt inputs become hard failures instead of recoverable parse errors.
