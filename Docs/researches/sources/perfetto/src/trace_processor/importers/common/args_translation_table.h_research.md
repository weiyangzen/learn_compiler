# Research: sources/perfetto/src/trace_processor/importers/common/args_translation_table.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/args_translation_table.h`
Purpose: declares translation rule storage and translation APIs for imported args.

Important symbols/configuration:
- `KeyType` enumerates supported translation cases.
- Public mutators add Chrome hash translations, native symbol mappings, and deobfuscation mappings.
- `SourceLocation` stores file/function/line metadata for native symbol translation.
- Declares constant raw key strings for every supported translation channel.

Dependencies/integration:
- Depends on `ArgsTracker`, `DeobfuscationMappingTable`, `TraceStorage`, and `ProtoToArgsParser::Key`.
- Defines `std::hash` specialization for `std::pair<MappingId, uint64_t>` to support the native symbol map.

Risks/study notes:
- Header-owned `std::hash` specialization is global and must remain consistent across translation units.
- Translation support is keyed by both string ids and `Variadic::Type`; adding new rules requires updating both rule storage and dispatch.
- The class mixes mutable rule population and read-side translation; initialization order in the larger context matters.
