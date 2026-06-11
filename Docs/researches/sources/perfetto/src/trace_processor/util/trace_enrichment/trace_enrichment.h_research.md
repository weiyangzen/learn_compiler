# Research: sources/perfetto/src/trace_processor/util/trace_enrichment/trace_enrichment.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/trace_enrichment/trace_enrichment.h`
Purpose: public API for combined enrichment workflows.

Important symbols/configuration: `EnrichmentConfig` captures explicit symbol paths, explicit ProGuard maps, auto-discovery toggles, verbosity/color flags, and environment-like directories (`android_product_out`, `home_dir`, `working_dir`, `root_dir`). `EnrichmentResult` contains `details`, serialized native symbols, serialized deobfuscation data, and `HasData()`.

Dependencies/integration: intended as the user-facing layer over symbolization and deobfuscation.

Risks/study notes: enum includes statuses like `kPartialSuccess`, `kSymbolizerNotAvailable`, `kDeobfuscationFailed`, but the visible implementation only sets a subset of them.
