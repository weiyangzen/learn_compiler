# Research: sources/perfetto/src/traceconv/trace_to_bundle.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_bundle.cc`
- Purpose: creates a TAR bundle containing the original trace plus enrichment artifacts (`symbols.pb`, `deobfuscation.pb`) so the trace becomes more self-contained.
- Important flow: reads the trace into `TraceProcessor`, adds `trace.perfetto` directly from path through `TarWriter`, builds `EnrichmentConfig` from `BundleContext`, calls `trace_processor::util::EnrichTrace`, and conditionally adds returned symbol/deobfuscation blobs.
- Risk/study notes: explicit map/symbol failures are treated as command failures, but optional enrichment can still succeed partially; stderr details are printed with `fprintf` instead of Perfetto logging to reduce noise.
