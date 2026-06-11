# Research: sources/perfetto/src/traceconv/trace_to_text_integrationtest.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_text_integrationtest.cc`
- Purpose: disabled golden test hashing the produced text output for both `.pb.gz` and `.pb` inputs.
- Study notes: shows intended determinism of `TraceToText(... skip_unknown_fields=true)`, but the test is disabled and depends on a fixed output hash.
