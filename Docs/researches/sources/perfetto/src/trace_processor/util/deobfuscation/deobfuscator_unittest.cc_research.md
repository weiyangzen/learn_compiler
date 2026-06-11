# Research: sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator_unittest.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator_unittest.cc`
- Purpose: executable spec for Proguard/R8 parser behavior, including ambiguity handling and multiple R8 retrace compatibility scenarios.
- Important symbols: custom `operator==` for `ObfuscatedClass`; tests for class/member parsing, duplicate detection, comments/blank lines, inline positions, class merging, overloads, and qualified method names.
- Dependencies/integration: validates that `deobfuscated_methods()` output matches expected flattening/collapse rules.
- Risks/study notes: tests show an important limitation/choice: duplicate obfuscated class mappings are rejected, so horizontal class merging is only supported when methods carry fully qualified original-class names.
