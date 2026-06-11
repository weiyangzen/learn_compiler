# Research: sources/perfetto/src/protozero/protoc_plugin/protozero_plugin.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/protoc_plugin/protozero_plugin.cc`
Purpose: main protozero C++ plugin generating writer classes and typed decoders in `.pbzero.h` plus an intentionally empty `.pbzero.cc`. Important symbols: `kMaxDecoderFieldId = 999`, writer field accessors, nested-message builders, generated decoder class with packed/repeated helpers, field metadata aliases, enum-to-string helpers, and extension wrappers deriving from the extendee message. Risks/integration: decoder accessors are omitted for field IDs above 999, so schemas with very large IDs remain writable but not strongly decodable through generated accessors; sdk mode changes includes; groups/weak imports are unsupported.
