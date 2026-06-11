# Research: sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator.h`
- Purpose: public declarations for Proguard/R8 deobfuscation parsing and packet generation.
- Important symbols: `MethodMapping`, `ObfuscatedClass`, `ProguardParser`, `ProguardMap`, `MakeDeobfuscationPackets`, `GetPerfettoProguardMapPath`, `ReadProguardMapsToDeobfuscationPackets`.
- Dependencies/integration: defines the in-memory mapping model used by the `.cc` implementation and tests.
- Risks/study notes: method mappings preserve optional line metadata for R8 inline support; `deobfuscated_methods()` intentionally collapses richer mapping detail to one string per obfuscated method name.
