# Research: sources/perfetto/src/trace_processor/util/trace_enrichment/trace_enrichment.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/trace_enrichment/trace_enrichment.cc`
Purpose: one-stop orchestration for trace enrichment: native symbolization plus Java deobfuscation.

Important symbols/configuration: discovery helpers collect candidate symbol binaries from mappings, system/home/AOSP/Gradle paths, and Gradle `mapping.txt` files. `EnrichTrace` builds a `profiling::SymbolizerConfig`, augments it from env/discovery unless disabled, runs `SymbolizeDatabase`, accumulates human-readable details, then loads explicit and auto-discovered ProGuard maps via `ReadProguardMapsToDeobfuscationPackets`.

Dependencies/integration: depends on trace processor SQL, file utils, symbolization subsystem, and deobfuscator APIs.

Risks/study notes: breakpad search paths are simply mirrored from native symbol paths. Error handling is asymmetric: explicit ProGuard map failures affect top-level status, but native symbolization failure only contributes detail text unless no data is produced at all. There is no deduplication of discovered paths/maps visible here.
