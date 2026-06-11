# Research: sources/perfetto/src/trace_processor/importers/proto/network_trace_module_unittest.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/network_trace_module_unittest.cc`
- Purpose: verifies parsing of single packets, per-packet bundles, and aggregate bundles, including emitted slice timestamps/durations and argument values.
- Key symbols: `NetworkTraceModuleTest`, `TokenizeAndParse`, `HasArg`, tests `ParseAndFormatPacket`, `TokenizeAndParsePerPacketBundle`, `TokenizeAndParseAggregateBundle`.
- Dependencies/integration: assembles a near-full trace processor pipeline with sorter, module registration, descriptor pool, clocking, and args extraction.
- Risks/study notes: tests confirm tokenization-time packet forging is observable only after full pipeline parse/sort; argument names form part of the externally visible contract.
