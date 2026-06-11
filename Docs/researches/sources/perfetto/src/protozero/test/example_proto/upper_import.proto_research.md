# Research: sources/perfetto/src/protozero/test/example_proto/upper_import.proto

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/example_proto/upper_import.proto`
Purpose: minimal proto used only to test public-import propagation.

- Important symbols: empty message `TrickyPublicImport`.
- Dependencies: proto2.
- Integration role: terminal node of the `library.proto -> galaxies.proto -> upper_import.proto` import chain.
- Risks: none in schema logic; failures here usually indicate codegen/include handling bugs rather than protobuf semantics.
- Study notes: presence of an empty message is enough to validate header visibility.
