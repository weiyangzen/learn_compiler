# Research: sources/perfetto/src/trace_processor/importers/proto/network_trace_module.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/network_trace_module.h`
- Purpose: declares the network trace importer and its tokenization-time expansion behavior.
- Key symbols: parse helpers, `PushPacketBufferForSort`, cached `StringId`s for args and protocol names, `package_names_`.
- Dependencies/integration: depends on packet-sequence state for de-interning and on generic proto importer infrastructure.
- Risks/study notes: comments make the contract explicit that only bundle packets are transformed at tokenization time.
