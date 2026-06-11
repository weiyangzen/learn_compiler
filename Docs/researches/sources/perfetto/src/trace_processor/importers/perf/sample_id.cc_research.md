# Research: sources/perfetto/src/trace_processor/importers/perf/sample_id.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/sample_id.cc`
- Purpose: parses trailing `sample_id` trailers attached to non-sample perf records when `sample_id_all` is enabled.
- Key symbols: `ParseFromRecord` skips to the trailer at the end of `record.payload`; `ReadFrom` decodes only the subset of sample-type fields allowed in sample IDs.
- Dependencies/integration: depends on `Record`, `PerfEventAttr::sample_id_size/sample_type`, and `Reader`.
- Risks/study notes: `PERF_SAMPLE_IDENTIFIER` overwrites `id_`; malformed size vs payload is detected early; this logic is ABI-sensitive because it relies on perf’s fixed trailer ordering.
