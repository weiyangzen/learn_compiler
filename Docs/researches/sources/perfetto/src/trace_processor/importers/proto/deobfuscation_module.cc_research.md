# Research: sources/perfetto/src/trace_processor/importers/proto/deobfuscation_module.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/deobfuscation_module.cc`
Implements the module that ingests `TracePacket::deobfuscation_mapping` packets. It stores raw mappings in `DeobfuscationTracker` for EOF-time application and incrementally updates `args_translation_table` by package/version, obfuscated class name, deobfuscated class name, and method member map. Dependencies are `DeobfuscationTracker`, `ArgsTranslationTable`, pbzero decoders, and interned strings. Risk: empty `package_name` short-circuits incremental table population, and only obfuscated methods, not fields, feed the translation table here.
