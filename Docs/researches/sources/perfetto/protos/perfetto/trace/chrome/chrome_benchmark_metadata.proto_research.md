# Research: sources/perfetto/protos/perfetto/trace/chrome/chrome_benchmark_metadata.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_benchmark_metadata.proto`
Purpose: host-side telemetry benchmark metadata embedded into traces. Key symbols: benchmark/story names, tags, timestamps, run index, failure flag. Dependencies: self-contained. Integration role: annotates traces with workload provenance rather than runtime app events. Risks/study: comments explicitly say this is emitted on the host, not device-side Chrome.
