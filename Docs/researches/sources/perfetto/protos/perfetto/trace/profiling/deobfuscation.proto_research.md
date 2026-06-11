# Research: sources/perfetto/protos/perfetto/trace/profiling/deobfuscation.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/profiling/deobfuscation.proto`
Purpose: carries R8/ProGuard-like deobfuscation mappings. Important symbols: `ObfuscatedMember`, `ObfuscatedClass`, `DeobfuscationMapping`; method members include obfuscated/source line ranges for inline-chain disambiguation. Integration role: imported by heap/profile schemas and emitted as `TracePacket.deobfuscation_mapping`. Risks/study: line-range semantics are crucial for correct inline method recovery; field/method name qualification rules are intentionally nuanced.
