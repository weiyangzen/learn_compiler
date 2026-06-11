# Research: sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator.cc`
- Purpose: parses Proguard/R8 maps, models obfuscated classes/members, detects some inline-chain cases, and emits deobfuscation trace packets.
- Important symbols: `ParseClass`, `ParseMember`, `ParseLineRange`, `FlattenClasses`, `ObfuscatedClass::deobfuscated_methods`, `ProguardParser::{AddLine,AddLines}`, `MakeDeobfuscationPackets`, `ReadProguardMapsToDeobfuscationPackets`, `GetPerfettoProguardMapPath`.
- Dependencies/integration: uses file I/O, string splitting, protozero heap buffering, and profiling/trace packet protos; converts external mapping text into in-trace `deobfuscation_mapping` packets.
- Risks/study notes: parser is intentionally strict and returns false/Status on many format deviations; inline-chain collapse is heuristic and line-range-driven; duplicate obfuscated class names are rejected, so some aggressive class-merging representations must instead use qualified method names.
