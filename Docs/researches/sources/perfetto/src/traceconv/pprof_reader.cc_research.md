# Research: sources/perfetto/src/traceconv/pprof_reader.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/pprof_reader.cc`
- Purpose: lightweight pprof inspection utility used by tests; loads a pprof file and exposes helpers for string lookup, function/location lookup, sample filtering, and value aggregation.
- Important symbols: `get_string_index`, `find_location_id`, `get_sample_function_names`, `get_samples`, `get_sample_value_index`, `get_samples_value_sum`. It depends on generated `third_party::perftools::profiles::gen` protobuf classes and `base::ReadFile`.
- Risk/study notes: all lookups are linear scans and missing data is fatal; `get_samples` assumes the first `location_id` is the most specific frame because the builder serialized locations leaf-first.
