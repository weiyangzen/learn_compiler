# Research: sources/perfetto/src/trace_processor/util/deobfuscation/BUILD.gn

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/deobfuscation/BUILD.gn`
- Purpose: GN definitions for the deobfuscation component and its tests.
- Important configuration: `perfetto_component("deobfuscator")` builds `deobfuscator.cc/h`; `perfetto_unittest_source_set("unittests")` builds `deobfuscator_unittest.cc`.
- Dependencies/integration: links base, profiling/trace protos, and protozero; the component boundary suggests reuse outside trace processor proper.
- Risks/study notes: componentization implies API stability pressure around mapping parsing and emitted packet format.
