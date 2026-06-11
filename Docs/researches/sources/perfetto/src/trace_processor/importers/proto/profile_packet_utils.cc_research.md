# Research: sources/perfetto/src/trace_processor/importers/proto/profile_packet_utils.cc

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_utils.cc`
- Purpose: implements path normalization for profile mappings.
- Key symbols: `ProfilePacketUtils::MakeMappingName`.
- Dependencies/integration: depends only on `base::StartsWith`; used by sequence-state code when converting mapping path components into a canonical mapping name.
- Risks/study notes: behavior is intentionally minimal; it prepends `/` for each component, then strips one slash only for the “single full path already absolute” case (`"//..."`).
